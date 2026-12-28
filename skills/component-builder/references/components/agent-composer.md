# Agent Composer

## Responsibility

Accepts an instruction and optional supported context to start or continue an agent task or conversation. PromptBox and AgentInput may be project aliases; LLMBox describes technology rather than user purpose.

## Decisions and boundaries

Define text, supported attachments, context references, model or mode controls only where actually available, submission destination, authentication, validation, loading, cancellation and recovery. Separate the composer from Conversation (message history) and Agent Workspace (full working environment). A bounded URL/upload generator remains Task Input. A decorative or recorded box is Demo, not a live composer.

## Verification

Verify keyboard submission and multiline editing, labels, attachment removal, pending and repeated submission, focus, errors, narrow screens, and real handoff. Never imply that mock controls execute tasks or perform external/paid actions merely to demonstrate the box.
