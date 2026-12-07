---
title: "Steadfast Update III - It's Coming Together"
description: "Since the last Steadfast update, which presented the Steadfast.rewrite tool and how it can be used for rewriting Ruby ASTs, further progress has been made, including an implementation of quote/unquote, an API for generating code by writing, well, code. Following is a discussion of my work on Steadfast in the last two weeks."
layout: article
---

> Steadfast is a new Ruby project that aims to provide a new way to dynamically
  generate Ruby code at runtime by synthesizing and manipulating ASTs, as an
  alternative to the common technique of calling `eval` with a dynamically
  generated string containing Ruby source code.

Since the [last Steadfast update](/articles/2026-11-22-steadfast-update-2),
which presented the `Steadfast.rewrite` tool and how it can be used for
rewriting Ruby ASTs, further progress has been made, including an implementation
of `quote/unquote`, an API for generating code by writing, well, code. Following
is a discussion of my work on Steadfast in the last two weeks.

## AST Utilities

When I started working on Steadfast, sketching use cases and trying to imagine
how it will be used, it became obvious to me that some utilities will need to be
included, in order to facilitate working with ASTs. In previous updates I
discussed the utility method `Steadfast.to_ast`, which takes a proc or a method,
and returns its AST. We can then manipulate the AST by rewriting it, or even
synthesizing a new method or proc around some part of the original AST. But
we'll also need some tool that allows us to actually run the code represented by
the rewritten AST. This is what `Steadfast.eval_ast` does. It takes an AST,
converts it to source code, and `eval`uates the code:

```ruby
# More info on Steadfast.quote below...
ast = Steadfast.quote { ->(x) { x ** 2 } }
lambda = Steadfast.eval_ast(ast)
lambda.(3) #=> 9
```

So, `eval_ast` can be regarded as a wrapper around `eval`. But actually, it has
a few more tricks up its sleeve. For example, you can pass a `receiver:` option
in order to perform an `instance_eval`:

```ruby
ast = Steadfast.quote {
  def foo_from_cache
    @cache[:foo] ||= :foo
  end
}
Steadfast.eval_ast(ast, receiver: some_object)
```

You can also use a binding if you want to use some local variables:

```ruby
x = 4
ast = Steadfast.quote(binding) { x + 3 }
Steadfast.eval_ast(ast, binding:) #=> 7
```

As you can see, you can evaluate any AST whether it contains a method
definition, a lambda definition, a sequence of statements, or a single
expression.

## Source Mapping and Backtraces

Another capability of `eval_ast` is source mapping. When executing modified
ASTs, any exception raised within the generated code may include incorrect or
non-sensical backtrace entries. Here's a simple example, where we raise an
exception in a bit of synthesized code:

```ruby
...
ast = Steadfast.quote(nil) { raise 'Hello' }
Steadfast.eval_ast(ast) # BOOM!!!
```

The backtrace will look something like this:

```
(steadfast-1):2:in 'Steadfast::AST#eval_ast': Hello (RuntimeError)
	from /home/sharon/repo/steadfast/lib/steadfast/ast.rb:66:in 'Kernel#eval'
	from /home/sharon/repo/steadfast/lib/steadfast/ast.rb:66:in 'Steadfast::AST#eval_ast'
	from examples/raise.rb:13:in '<main>'
```

Because the expression that raises the exception is synthesized (converted to
AST, then to source code, then `eval`ed), and because rewritten ASTs can contain
nodes coming from different code locations, we cannot just give `eval` a
filename and line number to associate with the `eval`ed code. Each line in the
generated source code may come from a different piece of code.

When Steadfast converts an AST to source code, it uses location information
included in each AST node to create a *mapping* between each individual line in
the generated code, and the original location (filename and line number) of the
source code from which the AST was generated.

This mapping can eventually be used to translate the backtrace for any exception
raised in the code. In the example above, the first backtrace entry shows the
location `(steadfast-1):2`, which means line 2 in the source file called
`(steadfast-1)`, which is just a unique label Steadfast assigns to the generated
code. This label is passed as the filename to `eval`, and is also used to add
source mapping entries as described above.

Steadfast includes a low-level API for translating backtrace entries:

```ruby
...
begin
  ast = Steadfast.quote(nil) { raise 'Hello' }
  Steadfast.eval_ast(ast) # BOOM!!!
rescue => e
  e.set_backtrace Steadfast.translate_backtrace(e.backtrace)
  raise
end
```

Here we wrap the code with `begin...rescue` block, and translate the exception
backtrace such that it will show the real location (filename and line number)
where the exception was raised:

```
examples/raise.rb:12:in 'Steadfast::AST#eval_ast': Hello (RuntimeError)
	from /home/sharon/repo/steadfast/lib/steadfast/ast.rb:66:in 'Kernel#eval'
	from /home/sharon/repo/steadfast/lib/steadfast/ast.rb:66:in 'Steadfast::AST#eval_ast'
	from examples/raise.rb:13:in '<main>'
```

But there's an easier way to do this, simply by passing the
`translate_backtrace: true` option to `eval_ast`:

```ruby
ast = Steadfast.quote(nil) { raise 'Hello' }
Steadfast.eval_ast(ast, translate_backtrace: true) # BOOM!!!
```

## Walking ASTs and Finding Nodes

Other utilities that Steadfast provides may be used for traversing ASTs
(iterating over all nodes in the AST), or finding specific nodes in a given AST.
`Steadfast.walk` may be used to iterate over nodes in the AST:

```ruby
# print all nodes in the AST
Steadfast.walk(ast)  { |n| p n }
```

`Steadfast.find` and `Steadfast.find_all` may be used to find one or more nodes
in an AST:

```ruby
# Find the first callsite with no receiver
Steadfast.find(ast) { |n| n in Ruby::Prism::CallNode(receiver: nil) }

# Find all literal integer nodes
Steadfast.find_all(ast) { |n| n in Ruby::Prism::IntegerNode }
```

## Code Templates, or Quoted Code

The original impetus for the Steadfast project was the desire to have a tool for
generating code of arbitrary complexity, and being able to inject pieces of code
into each other. `Steadfast#quote` is what permits it. It converts the given
block into an AST, interpolating any calls to `unquote` in the block:

```ruby
x = 3
ast = Steadfast.quote(binding) { 4 + unquote(x) } #=> 4 + 3
Steadfast.eval_ast(ast) #=> 7
```

You can think of `quote` as a way to write a code template, sort of like
interpolated strings (using double quotes), where the `#{}` syntax allows you
inject the result of any arbitrary computation into the string. This is what
`unquote` does. It computes the expression given to it (it can also be a block)
and translates the result into a node to be injected into the AST at the right
place. In other words, with `quote` you put code into quotes, and with `unquote`
you can escape momentarily from the quotes in order to compute some value or a
piece of AST to be incorporated into the quoted code.

Here's how we may use `quote` to build a general-purpose validation API. Let's
say we want to be able to create validators for values. For example, we might
want to verify that a value is an integer in a specific range:

```ruby
validate_foo = make_validator(Integer, 1..42)
validate_foo.(13) #=> 13
validate_foo.(:no) #=> BOOM!
```

Here's how `make_validator` may be implemented using `quote`:

```ruby
def make_validator(*conds)
  ast = quote(binding) {
    ->(v) {
      unquote conds.map { |c|
        quote { raise unless unquote(c) === v }
      }
      v
    }
  }
  Steadfast.eval_ast(ast)
end
```

As you can see, calls to `quote/unquote` may be nested. In this example, we
iterate over the passed `conds`, mapping each entry to a quoted statement
(`raise unless xxx === v`), where we inject the specific entry as a literal. The
mapped array of AST nodes is passed to `unquote`, which injects it into the
quoted code. When called with the arguments `(Integer, 1..42)`, `make_validator`
will generate the following code:

```ruby
->(v) {
  raise unless Integer === v
  raise unless 1..42 === v
  v
}
```

The `quote/unquote` way of generating code is surprisingly versatile. For
example, `quote` is used by Steadfast itself to do automatic backtrace
translation for exceptions, as discussed above:

```ruby
def eval_ast_wrapper_ast(node)
  Steadfast.quote(binding) {
    begin
      unquote(node)
    rescue Exception => e
      e.set_backtrace(Steadfast::SourceMapping.translate_backtrace(e.backtrace))
      raise
    end
  }
end
```

## More Tools for Synthesizing Nodes

In addition to `quote` and `unquote`, Steadfast also includes tools for
generating any kind of node or partial AST. The most general one is `make_node`,
which can be used to generate any kind of node from a string containing some
Ruby source code:

```ruby
Steadfast.make_node('def x(y); z; end')
```

This creates a `DefNode` containing a method definition. the utility of
`make_node` is that it allows us to create generic types of nodes which we can
then modify with `Steadfast.rewrite`. For example, here's how Steadfast rewrites
nested `quote` expressions inside calls to `unquote`:

```ruby
n2 = Steadfast.make_node("Steadfast::Quote.quote(binding) do\nnil \nend", location: n)
Steadfast.rewrite(n2, n2.block.body => n.block.body)
```

You'll have noticed that we also pass the location option, which allows us to
preserve the original node location which was rewritten. Along with `make_node`,
Steadfast provides additional tools for synthesizing nodes, for example
`make_literal`, which converts the given literal value into the corresponding
AST node, which works for any value that can be expressed literally: arrays,
hashes, integers, floats, symbols, strings, interpolated strings, nil, true,
false, class and module references:

```ruby
Steadfast.eval_ast(Steadfast.make_literal({ foo: 42 })) #=> { foo: 42 }
```

There's a few more of those: `make_statements` - for wrapping an array of nodes
in a `StatementsNode`, `make_parens` - for wrapping one or more nodes in a
`ParensNode`, and `make_lvar_read` - for generating a `LocalVariableReadNode`,
for example. In the future, Steadfast will include additional `make_xxx` methods
for generating different kinds of nodes.

## Higher-Level AST Wrangling: Inlining Method Calls

Now that the core functionality of Steadfast is implemented, I'm turning my
attention to higher-level tools that can be built on top of what Steadfast
already proposes. One such tool I'm currently researching is `Steadfast.inline`,
which may be used to inline method calls:

```ruby
l = ->(entries) {
  entries.each_with_object([]) { |e, a| foo(a, e) }
}
foo = ->(buf, e) { buf << "#{e.to_s(16)}\n" }
inlined_ast = Steadfast.inline(Steadfast.to_ast(l), foo: foo)
```

The inlined AST replace the foo call site with the actual foo implementation. It
will resemble something like the following:

```ruby
->(entries) {
  entries.each_with_object([]) { |e, a|
    a << "#{e.to_s(16)}\n"
  }
}
```

I'm specifically thinking about method call inlining in the context of
Papercraft. Having a general-purpose tool for inlining will make it possible to
compose a template that includes sub-templates (aka partials) or Papercraft
extensions (which are themselves Papercraft templates) into a single lambda that
doesn't need to make any method calls to render the different parts of the
template.

## Partial Evaluation

Another possibility for higher-level abstractions is to do implement [partial
evaluation](https://en.wikipedia.org/wiki/Partial_evaluation), where the a
generic code template may be "specialiized" by evaluating any parts of a given
AST which are "static". Here's an real-world example of code generation from the
[Minitest](https://github.com/minitest/minitest/blob/80ec90bbd9ccf1485da8959f743bf0b55eb2b19d/lib/minitest/spec.rb#L4-L22)
gem:

```ruby
def infect_an_assertion meth, new_name, dont_flip = false # :nodoc:
  block = dont_flip == :block
  dont_flip = false if block

  self.class_eval <<-EOM, __FILE__, __LINE__ + 1
    def #{new_name}(*args, **kws)
      raise "Calling ##{new_name} outside of test." unless ctx
      case
      when #{!!dont_flip} then
        ctx.#{meth}(target, *args, **kws)
      when #{block} && Proc === target then
        ctx.#{meth}(*args, **kws, &target)
      else
        ctx.#{meth}(args.first, target, *args[1..-1], **kws)
      end
    end
  EOM
end
```

This method is used to generate all the `must_be_xxx` methods used in the
Minitest spec API. What's interesting about the code tempalte above is that it
includes logic for handling different arities, and that logic will be present in
any method generated using this code template. For example, here's how
Minitest's `Expectations` module calls `infect_an_assertion`:

```ruby
# usage:
infect_an_assertion :assert_empty, :must_be_empty, :unary
```

This will result in the following code being generated:

```ruby
def must_be_empty(*args, **kws)
  raise "Calling #assert_empty outside of test." unless ctx
  case
  when true then
    ctx.assert_empty(target, *args, **kws)
  when false && Proc === target then
    ctx.assert_empty(*args, **kws, &target)
  else
    ctx.assert_empty(args.first, target, *args[1..-1], **kws)
  end
end
```

It's obvious from this code that one branch of the case statement will always be
taken, and the other branches will never be taken. A partial evaluation would be
able to take this generalized method, and specialize it for the arguments given
to `infect_an_assertion`, until we reach the following:

```ruby
def must_be_empty(*args, **kws)
  raise "Calling #assert_empty outside of test." unless ctx
  ctx.assert_empty(target, *args, **kws)
end
```

The partial evaluation consists of detecting any expression which only touches
static values (i.e. literals), and further analyzing control flow statements -
`if` and `case` statements to see if a condition can also be statically
determined.

## A Word About AST Optimizations and YJIT/ZJIT

So far, many of the usage examples I showed have dealt with various ways to
optimize Ruby code - tail call optimization, inlining method calls, etc. But
actually it is not clear to me that this in and of itself solves something that
Ruby doesn't already know how to do. In fact, Ruby's YJIT and (more recently)
ZJIT engines are pretty good at doing such optimizations automatically. So the
utility of doing all that effort at the AST level may be questionable, since it
does not bring any additional performance advantages to the table beyond what
Ruby already knows how to do. However, the technique of AST rewriting may be
utilized as an alternative to JITs, and may also prove useful for other
types of optimizations.

## What's Next for Steadfast

In the coming weeks I'll continue work on some higher-level abstractions: method
call inlining, loop unrolling, and partial evaluation. I'll also add additional
scenarios to the `Steadfast.quote` tests, based on my research in the last few
months. Finally, I'll add support for running Steadfast on Ruby 4.0 (currently
Steadfast requires Ruby 4.1, which is due to be released on Christmas day!)
