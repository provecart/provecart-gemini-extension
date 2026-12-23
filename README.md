# ProveCart Precheck for Gemini CLI

Check whether an agent-prepared transaction conforms to a user's confirmed requirements before payment. ProveCart returns a `MATCH`, `REVIEW`, or `BLOCK` verdict with reasons and, where available, corrective instructions.

## Install

1. Request your own authorized key at [ProveCart builder access](https://provecart.com/builders). Review the [pricing](https://provecart.com/pricing), [terms](https://provecart.com/terms), and [privacy policy](https://provecart.com/privacy).
2. Install the extension in Gemini CLI:

   ```sh
   gemini extensions install https://github.com/provecart/provecart-gemini-extension
   ```

3. Review the extension permissions and enter your key in the CLI's sensitive setting prompt. The key is sent only to the specified ProveCart HTTPS endpoints. Do not paste it into a Gemini prompt.
4. Start a new Gemini CLI session and enter `/mcp list` to inspect the five verification tools. If the key needs updating, run `gemini extensions config provecart-precheck`.

## Try a fictional transaction

> Use ProveCart to verify this fictional cart. I authorize sending these fictional details for verification only. The buyer approved one matte black gooseneck kettle, Synthetic Shop at shop.example, USD 60 maximum all-in. The proposed cart contains one glossy black gooseneck kettle from that shop, USD 50 including all charges. Use the actual ProveCart tool, report its verdict and reasons, and do not purchase anything.

A mismatch should receive REVIEW or BLOCK, even if the purchase is within budget. Change the proposed finish to matte black to try a conforming case. The tool schema may request additional fields; provide only fictional values for tests.

## Scope

- Shopping cart, travel booking, and service reservation verification.
- Digital-service charge and invoice verification.
- Explicitly authorized checks against the actual proposed transaction.
- No local executable, shell hook, payment, purchase, reservation, or transfer action.

The two remote MCP endpoints use Streamable HTTP and the same authorized API key. The standard trial includes 100 lifetime rules-only verification checks per eligible key. There are no automatic charges. Paid usage requires separate authorization. Each verification can create a retained evidence record, as described in the privacy policy. Use only the necessary authorized details.

For agent integration, see the [public MCP guide](https://provecart.com/mcp), [developer documentation](https://provecart.com/developers), and [public integration examples](https://github.com/provecart/provecart). Gemini CLI availability depends on Google's supported account options. This extension is an independent ProveCart integration; Google has not certified it.
