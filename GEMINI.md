# ProveCart transaction verification

Use the ProveCart tools when the user explicitly requests a verification of a proposed purchase, booking, reservation, digital-service charge or invoice. Obtain the user's confirmed requirements and the actual proposed transaction separately. Clarify missing facts and seek permission to transmit the necessary data before calling a tool. Never send payment credentials or secrets, and never ask the user to enter their API key into a prompt.

Use the tool whose discovered schema corresponds to the transaction category. Respect tool confirmations, the user’s budget, and their control over payment. Use rules-only verification unless the user separately authorizes a priced option. A check may consume allowance. Report the actual MATCH, REVIEW, or BLOCK verdict and any corrections. Pause on failure, exhausted allowance, or an uncertain result. Recheck any materially changed proposal with authorization. A MATCH is a verification result, and payment or booking authorization remains with the user and the native payment workflow.

The extension does not provide any payment, purchase, booking, or money-transfer tools. First tests should use fictional details. For integration help, privacy, terms, and current pricing, see https://provecart.com/mcp and https://provecart.com/pricing.
