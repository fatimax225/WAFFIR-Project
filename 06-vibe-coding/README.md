# 06 — Vibe Coding and AI-Assisted Development

## What is vibe coding?

Vibe coding is an informal term for an iterative development workflow in which a person describes desired behavior or interface changes in natural language, uses an AI coding assistant to generate or modify code, then reviews, tests, and refines the result.

It does not remove the need to understand the code, validate behavior, or review security and quality.

## Workflow used as a learning model

1. Describe the user problem and expected outcome.
2. Provide relevant context: framework, files, current behavior, constraints.
3. Ask for a small, specific change.
4. Review the generated code and affected files.
5. Run the application and reproduce the intended flow.
6. Inspect errors and edge cases.
7. Ask for a focused correction.
8. Save a working version and document the change.

## Prompt template

```text
Context:
I am building WAFFIR, an Arabic-first group-buying application.

Current behavior:
[Describe what currently happens.]

Expected behavior:
[Describe what should happen.]

Constraints:
- Preserve the existing visual identity.
- Keep the interface responsive.
- Support Arabic RTL.
- Do not change unrelated components.
- Explain which files need to change.

Please:
1. Identify the likely cause.
2. Propose the smallest safe change.
3. Implement the change.
4. Explain how I can test it.
5. Mention any assumptions or risks.
```

## Good practices

- Ask for one bounded change at a time.
- Share the exact error message and relevant code.
- Keep backups or use Git commits before major changes.
- Review diffs rather than blindly accepting generated code.
- Test mobile and desktop layouts.
- Check accessibility and RTL behavior.
- Never paste API keys, passwords, or private customer data into prompts.
- Do not claim that code works until it has been run and tested.

## Learning outcomes to record

- Turning a product request into a technical instruction.
- Refining prompts when the first result is inaccurate.
- Understanding generated code.
- Debugging layout and JavaScript issues.
- Maintaining consistency across multiple screens.
