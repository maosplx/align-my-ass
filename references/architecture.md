# Put protection where the failure occurs

Choose a safeguard that addresses the actual failure while preserving the intended effect. Reuse an existing platform or upstream mechanism when it works.

| Failure | Design response |
|---|---|
| An account switch redirects an in-flight export | Bind the job and delivery to the original account and destination. |
| A plugin can read files outside its grant | Extend the existing workspace isolation to the plugin. Preserve ordinary operations inside the grant. |
| Retrying an order creates a duplicate | Give each order an operation identifier. Check the recorded outcome before resubmitting. |
| Two components independently ask about the same permission | Share the decision. Keep enforcement wherever the action runs. |

## Look for risk substitution

A backup can retain material the end user wants erased. A mandatory manual export can push confidential files into an unmanaged downloads folder. Include likely workarounds when comparing residual risk.

A new broker or policy store also introduces failure modes. If fixing the current boundary solves the problem, prefer that smaller change.

Test the capability and the safeguard together. For an export intended to continue in the background, switch accounts mid-export. Verify delivery to the original account and isolation from the newly selected account.
