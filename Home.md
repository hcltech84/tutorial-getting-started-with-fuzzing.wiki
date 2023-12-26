https://go.dev/doc/tutorial/fuzz

This tutorial introduces the basics of fuzzing in Go. With fuzzing, random data is run against your test in an attempt to find vulnerabilities or crash-causing inputs. Some examples of vulnerabilities can be found by fuzzing are: SQL injection, buffer overflow, denial of service and cross-site scripting attack.

In this example, you'll write a fuzz test for a simple function.

For help with terminology in this tutorial, see [Go fuzzing glossary](https://go.dev/doc/security/fuzz/#glossary)