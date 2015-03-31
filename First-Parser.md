# Creating Your First Parser

Parsers in Antelope are relatively simple to create - the
interface that Antelope uses to interface with a programmer is
meant to be simple, and understandable; it was also designed to
reflect the interface of Yacc and Bison, while being much more
lax with its interface.  Antelope posits its interface within
'ace' files.

We're going to create our own, simple language to show the basic
syntax.  We're going to want to have it generate into Ruby.

## Initial Syntax File

```
# This is a comment.  Anything after the # is ignored.
%require "~> 0.3" # This requires a specific version of Antelope.
                  # If you attempt to compile the file with a version
                  # of Antelope that doesn't match this, Antelope
                  # _will_ error.
%generator "ruby" # The generator that Antelope will use for the
                  # output format.  This is determined by what
                  # Antelope can support.  `null`, `output`, `ruby`,
                  # and `c` re all provided by default.

%define ruby.error-class {SyntaxError} # This is a definition for the
                  # Ruby generator.  It is the error class that is
                  # raised.
%define output.panic-mode true # If the output generators should
                  # output "panic mode" code.  This is turned off by
                  # default; more on panic mode later.
%define output.verbose true # Output verbose information about the
                  # parser.  The only generator that actually uses
                  # this define is Output.

%terminal NUMBER  # Defines a terminal named `NUMBER`.  This can be
                  # used within the grammar.
%terminal IDENTIFIER
%terminal EXPONENTIATE "^" # Defines a terminal named `MULTIPLY`.  Unlike
                  # before, however, a representative token is used to
                  # make the debug information easier to understand.
%terminal MULTIPLY "*"
%terminal DIVIDE "/"
%terminal ADD "+"
%terminal SUBTRACT "-"
%terminal LPAREN "("
%terminal RPAREN ")"

# This represents a code block that is copied directly into the output
# of Antelope.
%{
# encoding: utf-8
%}

# This is the boundry between the "directives" and the "productions".
# Above are directives that are used for Antelope to compile the
# parser.
%%

# Productions are a set of terminals and nonterminals that reduce to
# a nonterminal.  A "nonterminal" is a term that defines an abstract
# concept.  For example, an `expression` may represent any of the
# operations.

# The typical naming scheme for nonterminals is thus: if a nonterminal
# _may_ exist, then it ends in `.maybe`, and one of its productions is
# `nothing`, which is a special nonterminal that should not be defined
# by the user (it represents literally nothing).
# It is also common to align, for multi-line productions, the "or"
# symbol (`|`) with the colon (`:`).

body: expressions.maybe;
expressions.maybe: expressions | nothing;
# It turns out, semicolons are optional!
expressions: expressions expression
           | expression

# `error` is also a special nonterminal; I'll explain it later.

expression: expression ADD expression
          | expression SUBTRACT expression
          | expression MULTIPLY expression
          | expression DIVIDE expression
          | expression EXPONENTIATE expression
          | LPAREN expression RPAREN
          | LPAREN error RPAREN

# This is also the boundry between the "productions" and the "output".
%%

# This is the contents of the output of Antelope.

module MyLibrary
  module Parser
    # The output by Antelope.
    %{write}
  end
end
```

This is the basic setup for an Ace langauge file.  The directives
at the beginning take their syntax from Bison and Yacc.  Directives
are formatted like `%<name> [<arguments>]*`; each argument can be
plain text (`something`), quoted (`"something"`), in braces
(`{something}`), or in carets (`<something>`).  Some directives
sometimes require a specific type of argument to represent something.

There are a few accepted directives by default.

- `require`: This requires one argument.  This dictates the versions
  of Antelope the Ace file can be compiled with.
