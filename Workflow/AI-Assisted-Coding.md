# AI-assisted coding

Coding assistants can help explain unfamiliar APIs, draft small functions, and review changes. Treat generated code as an untrusted contribution until it has been inspected and tested.

## Simple workflow

1. Describe one concrete problem and the expected behavior.
2. Provide only the relevant code and constraints, after removing sensitive information.
3. Ask for a small change and an explanation of assumptions.
4. Review the diff against official documentation.
5. Run Studio tests and fix any issues before merging.

A generic review prompt:

> Review this Luau function for incorrect API usage, nil handling, resource cleanup and server/client trust boundaries. Explain any issues with a small reproducible case. Do not change unrelated behavior.

Do not paste API keys, private player records, proprietary assets or entire private repositories into tools without appropriate authorization. Check tool-generated dependencies and commands before executing them. Never claim that a change was tested if it was only reviewed.
