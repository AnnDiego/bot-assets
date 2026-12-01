# Save your Grok Imagine favorites

A short guide for curating and backing up the images and videos you have hearted on Grok Imagine.

**The point: every image keeps its prompt.** Saving images by hand gives you a pile of files with no idea how you made them. This export keeps each image or video tied to its own prompt, its Imagine post link and an edit flag, in a single CSV and right next to the file wherever it lands: alongside the files in Google Drive or your folder, and as the title and caption in Apple Photos if you add the optional album. So you can find a piece by what you typed, and re-make or remix it later.

> **Tip: work in Flat view from the start.** In the All tab, open View and choose Flat. Grouped view shows one tile per project, and hearting, tagging or deleting that tile only affects its cover item. In Flat view every image and video gets its own tile, so each action applies to exactly what you see. For multi-selecting, also filter to just Videos or just Images and switch to Compact. Every tile is then the same size in even rows, which makes selecting much easier.

## Curate, then export

Work in batches. You do not have to finish everything in one pass.

1. On [grok.com/imagine](https://grok.com/imagine), heart the items you want to keep.
2. When a batch feels complete, check it on your Liked page ([grok.com/imagine/saved/liked](https://grok.com/imagine/saved/liked)), then ask your bot to export the batch. Grok's own multi-select Download saves only the files. The bot export also captures each prompt and adds it to your CSV.
3. Repeat whenever you have another set ready.

**Edits only show their latest edit prompt** (for example, “brighten this” or “add a leaf”), not the original full prompt. If you want the fuller starting prompt, heart the original or parent of an edit as well as the version you like.

You do not need to heart work you already made through the image API and saved in your own project folders. Heart those only if you also want this export to capture their prompts.

## What the export captures

For each liked item, the export saves:

- The full-resolution image or video
- The prompt, when one is shown
- A link to the Imagine post (it keeps working unless you delete the item in Grok)
- A best-guess flag for whether the prompt is an edit
- A flag for prompts that reference another image
- Pair hints for items that look like versions of the same idea

Files are named `N_grok-image-<id>.jpg` (or `.png`) and `N_grok-video-<id>.mp4`, with `N` matching the `index` column in the CSV. Everything lands in one folder, next to a single master spreadsheet: `grok_imagine_favorites.csv`.

## Where your favorites go

Your bot downloads everything on its own computer, then saves each batch to the main storage you picked at setup. The CSV always comes along, so no image arrives without its prompt.

**Main storage (pick one).** This is the flat home for every file plus the master CSV.

- **Google Drive folder (the default).** The bot uploads the files and the CSV to a folder such as "Grok Imagine Favorites" through its Google Drive connector. This works even if you only use X and Grok on your phone: open the folder in the Drive app, and save any image to your camera roll in a couple of taps.
- **Plain folder or zip.** The files plus the CSV, to keep wherever you like.

**Optional extra: Apple Photos album (Mac).** If your bot can reach your Mac, it can also import each batch into an album (for example "Grok Imagine Favorites"), on top of your main storage and kept separate from it. Each item's title is its CSV filename and its caption is its prompt, so the prompt shows in Get Info (the info pane) and you can search Photos for words from it. The first run brings up a macOS prompt asking to let it control Photos; click OK once. With iCloud Photos on, the album syncs to your iPhone.

**One-time sign-in.** To reach your Liked page, your bot signs in to grok.com once in its own browser. You do this through a screen handoff, which works from your phone too. Your password goes into the sign-in page, not the chat.

## Batching

There is one master CSV, not a new file per run. A `batch_date` column marks which export a row came from. Numbering continues across batches (batch 2 picks up where batch 1 left off).

Items are deduped by post id, so it is safe to leave already-saved items hearted, or to unheart them after they are exported. Whichever you prefer. If you want a clean Liked page, you can select-all and unheart after each batch.

**Tip: keep a backup in Grok with a "Saved" tag.** Instead of deleting a batch after it's exported, create a tag (for example, "Saved"). On the Liked page, select all and choose **Add to Tag → Saved**, then check that everything shows up under Saved. Back on Liked, select all again and choose **Remove from Tag**, which removes the items from the view you're in. Liked is now clear for the next batch, and the exported items still live in Grok under Saved. Don't delete them: deleting removes them from Grok for good, and your only copy is the export.

**Tip: keep two tabs open.** Moved items still show up under All, so open one tab on the All view and another on your Saved tag. Then you can check back and forth to see what's already saved while you heart the next batch. Re-hearting something that's already saved is fine: the export skips anything already in the CSV.

In testing, two full Liked-page batches were 54 items each, and clearing the page afterward showed no hidden backlog. Your counts may differ.

## Limits to know about

- **Some items have no prompt.** That is common for photos you uploaded yourself, and for images built only from reference pictures with nothing typed in the prompt box. The CSV leaves `prompt` blank and notes this.
- **`@Image` references point at uploads**, not at a reusable public file. To recreate one of those, you will need the referenced image as well as the prompt.
- **Video prompts may be JSON** (shot, motion, lighting, and so on) rather than a short sentence. They can also get truncated, so check `notes` if a video prompt looks cut off.

## Pairing versions later

After the export, use the `pair_hint` column to group related items—same-prompt sets, a still and its video, or an original next to an edit. The flags are a starting point. Open the files side by side when you want to choose a v1 or v2, or to reconnect an edit with its parent.

## Re-feed a prompt into Grok

**On the web:** open [grok.com/imagine](https://grok.com/imagine), paste the prompt, and generate. If `edit_flag` is `yes`, or `uses_reference` is `yes`, attach the original or referenced image too; the prompt alone is usually not enough.

**With the image API:** use the prompt as the generation input. Treat `edit_flag=yes` rows as image-edit requests (they need a source image). Treat `edit_flag=no` rows as fresh generations. If `uses_reference` is `yes`, include the referenced image with the request.

The `post_url` column is handy if you want to look at the item on Imagine again.

## CSV columns

| Column | What it is |
| --- | --- |
| `index` | Stable number, also used in the filename |
| `batch_date` | Which export run added the row |
| `filename` | The saved image or video in this folder |
| `media_type` | `image` or `video` |
| `prompt` | The prompt text, or blank if none was shown |
| `post_url` | Link to the Imagine post |
| `edit_flag` | `yes`, `no`, or `unsure` — a guess at whether this is an edit |
| `uses_reference` | `yes` if the prompt cites another image (`@Image…` or a similar reference) |
| `pair_hint` | Suggested grouping so you can compare related versions |
| `notes` | Dimensions, missing prompts, parent/source traces, and other caveats |

## Optional: delete what you don't want (tested 2026-11-28)

Grok Imagine has no "untagged" filter, and the All view groups items by project (each tile is one Imagine conversation), so "All minus Saved" can't be computed reliably. The safe way to clean up is a **Delete** tag:

1. Create a tag named **Delete**.
2. Add to it only the items you definitely don't want. Tip: use the Flat view so you see every item, not just each project's cover.
3. Open the Delete tab, Select all, then Delete. Grok asks "Delete N items? This cannot be undone." Deleted items are gone for good.

What we learned from testing:
- **Deletes are per item, never per project.** Deleting one item from a project leaves its siblings and the project tile in place.
- **Tagging a project tile tags only its cover item.** Tagging the Grouped tile for a 4-item project tagged just the one item shown on the tile, and deleting it removed only that item. To clear a whole project, tag every item in it, which is easiest in Flat view.
- When every item in a project is deleted, its tile disappears from All.
- Deleting items in the Delete tag never touched anything in Saved.
- Export first, then delete. A deleted item's page returns "Asset not found".
