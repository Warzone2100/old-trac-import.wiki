Control structures are used to control the program flow.

## if statements
if statements are used to control which bits of code are executed. The simplest form is:
 if (<bool exp>)
 {
  &lt;code&gt;
 }

In this form if `<bool exp>` evaluates to true, then the script code `&lt;code&gt;` is executed, otherwise the code is ignored.

Examples:
 if (<bool exp>)
 {
  &lt;code&gt;
 }
 else
 {
  <other code>
 }

 if (<bool exp>)
 {
  &lt;code&gt;
 }
 else if (<other bool exp>)
 {
  <other code>
 }
 else
 {
  <yet another code>
 }

## while statements
While statements allow `&lt;code&gt;` to be executed as long as `<bool exp>` evaluates to TRUE. This allows for looping a specific piece of `&lt;code&gt;`. Be careful to not create an infinite loop:
 while (<bool exp>)
 {
  &lt;code&gt;
 }

[Scripting manual]
[Category:Scripting manual ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Scripting_manual#)
