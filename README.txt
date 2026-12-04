Hi Nathan,

We were planning to use the requestParameters column specifically to identify leaving service quote-related interactions from WebQuoteSummary, to derive the following behavioural features:

- Leaving service quote count in the last 12 months.
- Leaving service quote count in the last 90 days.
- Days since the last leaving service quote.

The other proposed behavioural features, such as retirement planning, transfer intent and investment switch activity, can be derived using the jobTypeDescription column.

Considering the PII privacy risk, we will exclude requestParameters. Could you please confirm if there are any alternative structured fields or specific jobTypeDescription values that can help us identify leaving service quote-related interactions?

Thanks,
Vijay
