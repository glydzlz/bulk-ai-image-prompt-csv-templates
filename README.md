# Bulk AI Image Prompt CSV Templates (Free & Import-Ready)

A curated collection of clean, UTF-8 CSV prompt templates designed for batch AI image generation workflows. Every file follows standard CSV escaping, so you can import it into a spreadsheet-driven image generator or parse it with a custom API script.

## What's Included

| File | Rows | Use Case | Suggested Models |
| :--- | ---: | :--- | :--- |
| [`01-meta-tiktok-ad-creatives-60.csv`](templates/01-meta-tiktok-ad-creatives-60.csv) | 60 | Square (1:1), feed (4:5), and vertical (9:16) ad variations | Seedream 5.5, GPT Image 2.5 |
| [`02-ecommerce-product-variations-20.csv`](templates/02-ecommerce-product-variations-20.csv) | 20 | Consistent product shots across lifestyle and studio scenes | Nano Banana 2.1, FLUX 3.1 |
| [`03-apparel-ghost-mannequin-en-fr.csv`](templates/03-apparel-ghost-mannequin-en-fr.csv) | 15 | Flat-lay and hanger photos to pure-white ghost mannequin briefs (EN and FR) | Nano Banana 2.1, GPT Image |
| [`04-fantasy-rpg-icons-20.csv`](templates/04-fantasy-rpg-icons-20.csv) | 20 | Matching-style inventory icons, including potions, equipment and chests | GPT Image 2.5, Z-Image |

The 60 ad prompts come from an existing test batch. The product, apparel and icon sheets are reusable briefs; review output against your source assets before use. Model names are starting points for experimentation.

## CSV Format Rules (Avoid Import Errors)

Unescaped commas can split a prompt into multiple cells. The templates follow three rules.

1. **Header row**. The first column is named `prompt`.
2. **UTF-8 encoding**. Accents in French and other languages remain readable. If Excel prompts for encoding, choose UTF-8 when importing the CSV.
3. **CSV quoting**. Fields containing commas or line breaks are double quoted. A literal double quote inside a quoted field is escaped as `""`.

Need to clean or validate your own prompt list before running a batch? You can use the free, browser-side [CSV Prompt Formatter & Validator](https://bulkimgflow.com/free-ai-prompt-csv-formatter). It runs locally in your browser and requires no login.

## How to Run These Templates

- **API / Scripts**. Parse the `prompt` column in Python or Node and pass each row to your preferred image API.
- **No-Code Batch Workspace**. Import the `prompt` column into your preferred workspace, such as [BulkIMG Flow](https://bulkimgflow.com/bulk-ai-image-generator) or its [Flow Bulk Image Generator Workspace](https://bulkimgflow.com/flow-bulk-image-generator). For an importer that accepts a single column, keep only `prompt`.
- **Model and Reference Settings**. For a batch-wide aspect ratio, split the ad sheet by `aspect_ratio` and set each batch's ratio in your generator. Supply an image of the actual product or garment for the reference-based sheets. The apparel sheet stores the French version in `prompt_fr`; copy that column into `prompt` for a French-language batch.
- **Pre/Post-Processing**. For resizing or padding mixed-ratio product photos to white 1:1 squares, see the browser-only [Bulk Resizer](https://bulkimgflow.com/free-bulk-image-resizer) and [Bulk Square Image Maker](https://bulkimgflow.com/free-bulk-square-image-maker).

## License

[MIT](LICENSE). The templates are free to reuse for commercial e-commerce catalogs, ad testing and creative projects.
