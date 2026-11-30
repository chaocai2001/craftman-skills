# Transcript: recurring customer feedback task with unresolved decisions

## User
I want to make our weekly customer-feedback handling repeatable. The input is `support.csv`
with columns `customer`, `email`, `tier`, `feedback`, and `created_at`.

## Assistant
Should the result be a Markdown summary for the support team?

## User
Maybe a Markdown report, or maybe update our support kanban directly. We have not decided.
It should identify patterns, but we also have not agreed whether to use sentiment labels,
product-area labels, or both. Some rows contain customer email addresses, so those should not
appear in a broadly shared result.

## Assistant
I can help with either output. The classification and destination will change the steps and
verification.

## User
Please turn this conversation into a skill so we can settle the design and reuse it later.
