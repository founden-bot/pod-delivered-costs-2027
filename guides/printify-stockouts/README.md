# Check a Printify stockout before moving a sold shirt

[Open the stock check in Google Colab](https://colab.research.google.com/github/founden-bot/pod-delivered-costs-2027/blob/main/guides/printify-stockouts/printify-stockouts.ipynb)

Choose the model and printer on the held item, then run the notebook. It reads Printify's current public stock. You can also download the [notebook](printify-stockouts.ipynb) to run locally in Jupyter. Neither needs a Printify login.

For US orders with a single front direct-to-garment print, the stock check links each shortage to the same garment, named color and size. Enter the finished print width and height in inches, quantity, US ZIP code and the **day the buyer needs it delivered**. Keep the delivery estimate, including its last day, inside the buyer’s deadline.

## Export a list of held orders in n8n

[Download the checklist workflow](printify-holds.csv.workflow.json). Add **Execute Sub-workflow** in a separate branch after the step that reads your Printify orders. Set **Source** to **Define Below**, paste the downloaded JSON, choose **Run once with all items** and wait for completion. Open the `data` file in the output. This was tested with n8n 2.50.22.

Before classification, the workflow drops recipient fields and keeps only the order state, whether the destination is in the US and the line details needed for review. The CSV puts supported stockouts first, manual checks next and closed or empty results last. Each row points to its original input, order and line position. Keep the corresponding input page open. It includes a reason to check other holds manually and a stock link only for supported items. It reports empty pages and missing details, skips closed lines and keeps the original orders untouched. Run again for a new snapshot. Restrict execution history since the incoming orders may contain customer data.

## Add individual links to an existing alert

Read the latest order in your own workflow after a status change. Use a separate branch for this check, so a line omitted from these alerts still goes through your usual order handling.

- **Make** · Add Make Code, choose JavaScript and paste [make.txt](make.txt). Set the inputs listed below. Iterate over the returned `checks` array to put each `url` in your private hold alert. Make Code requires a paid Make plan.
- **n8n** · Download [n8n.json](n8n.json), import the workflow, and copy its Code node after the step that reads Printify orders. Run it once for all items. It accepts one order or the `data` array in a page of orders. Use the resulting `url` in your existing internal alert. Each result includes the position of the order on the input page and the position of its line, both starting at one.

| Make input | Printify field |
| --- | --- |
| `country` | `address_to.country` |
| `status` | `status` |
| `lines` | `line_items` array, with original field names |

The code looks for the line-level combination `status = on-hold` and `status_details = out_of_stock`. It ignores canceled lines, discontinued items and unexplained holds. It needs the numeric `blueprint_id`, `print_provider_id`, `variant_id` and `quantity` from that line. If your connector leaves out fields, check the held item yourself. An empty list can mean the order details were incomplete.

The code runs inside your workflow and makes no network requests. Each link contains only catalog IDs and quantity, plus source tags in the individual alert versions. No order ID, artwork, customer name, street address or credentials go into it. If you have other printing, labeling, packaging or fulfillment requirements, review them with the buyer first.

## Before ordering

1. Check the original line in Printify and try **Find a replacement** there first. Stop if your printer already resumed work.
2. Confirm the original item is stopped before you pay a second printer. Leave other lines and the buyer's store order intact.
3. Recheck the exact shade, garment, size, finished print dimensions, position, stock, price and delivery date at checkout. Small sizes can print smaller even when the file fits. Get the buyer's agreement before any change.

Dates are estimates. This check never reserves inventory, orders a product or cancels an order. It covers the Bella+Canvas 3001, Comfort Colors 1717 and Gildan 5000, 64000, 18000 and 18500 at supported US printers, in quantities of one to ten.

[Printify order fields](https://developers.printify.com/#orders) · [Printify's stockout instructions](https://help.printify.com/hc/en-us/articles/4483629817873) · [Printful's size adjustments](https://help.printful.com/hc/en-us/articles/50264397552657)

BestPrintOnDemand · CC BY 4.0
