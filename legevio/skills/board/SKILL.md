---
name: board
description: Lay screens, mockups and notes out on a Planning sheet of a Legevio project, with arrows between them, and add the pictures that are not in the project yet. Use when the person says "put these screens on the board", "lay out the interface screens", "make a screen map", "show the flow between the screens", "add this to Planning", "add these pictures to the project", "start the arrow at this button", "make the screens clickable", or asks to arrange pictures on a sheet.
argument-hint: "[which screens or which sheet, or empty]"
---

# Lay screens out on a Planning sheet

Follow the working loop in the `legevio` skill. This skill adds the details for the Planning board.

A Planning sheet is a large canvas of cards. A card that shows a picture file of the project is a **screen**: the sheet draws the picture at the card's width, so a row of screens reads as a layout. Other cards are notes. Arrows connect cards, and an arrow that leaves a screen can start at a spot inside its picture, such as a button. The person looks at the sheet in Legevio under **Planning**, moves cards by hand and zooms out to see all of it.

## Hard rules

- **A screen shows a picture file of the project.** A picture that is on this computer and not yet in the project's Files you add yourself (step 2), when your connection has `add_local_file` or `start_file_upload`. Without them, name the missing pictures and ask the person to add them, or to connect this app again with the **Add pictures** permission.
- **Where the pictures you add live.** In a solo project (`workspaceId` null) the original stays on this computer, in `~/Legevio/<projectId>/`, and Legevio keeps a small preview. In a team project it goes into your person's Google Drive, in the folder `Legevio / {project}`, so every member can open it. Add only what the person asked to put on the board, and say in your report what you added.
- **Add beside what is there.** Never move or rewrite the person's cards unless they asked for a new layout. Nothing can be deleted through the connection: to remove a card, tell the person which one.
- **One sheet per call, from its latest revision.** A write to an existing sheet carries the revision of your last read of that sheet.
- **A sheet is a working surface, not Project Memory.** Nothing on it is accepted project truth, and nothing on it needs review.

## 1. Read

1. If needed, use `list_projects` with `compact: true` and a title fragment in `q`. Confirm the project and workspace if several match. Read `get_project_state` without filters for working rules once per project each session. Read it again if `stateUpdatedAt` differs from the full page’s `updatedAt`.
2. `list_files` with `kind: "image"`. Each file says `hasPreview`.
   - `hasPreview: true`: the sheet shows the picture.
   - `hasPreview: false`: the sheet shows the picture only on the device the file was added from, small, and only the file's name anywhere else. Tell the person which files these are. A picture you add in step 2 gets its preview; one the person dropped in from their computer stays on that device and has none.
   - `source: "computer"`: the original is on the computer it was added from, at `~/Legevio/<path>`.
3. `get_board`: the sheets with their revisions. To add to a sheet, read it with its `sheetId` and look at where its cards are.

## 2. Add the pictures that are missing

Skip this when every picture is already in `list_files`. Each one must be a PNG, JPEG or WebP.

### In a solo project (`workspaceId` null): the original stays on this computer

1. Copy the picture into `~/Legevio/<projectId>/` (Windows: `$HOME\Legevio\<projectId>\`). Keep its name. If a different file already has that name there, pick a free one such as `name (2).png`: both are kept.
2. Its SHA-256 in lowercase: `shasum -a 256 <file>` (macOS), `sha256sum <file>` (Linux), `(Get-FileHash -Algorithm SHA256 <file>).Hash.ToLower()` (Windows PowerShell).
3. Make a preview with the tools you have: at most 640 px on the long side, at most 256 KiB, JPEG is fine.
   - macOS: `sips -Z 640 -s format jpeg <file> --out preview.jpg`
   - Windows PowerShell:
     ```powershell
     Add-Type -AssemblyName System.Drawing
     $src = [System.Drawing.Image]::FromFile("<file>"); $k = [Math]::Min(1, 640 / [Math]::Max($src.Width, $src.Height))
     $dst = New-Object System.Drawing.Bitmap ([int]($src.Width * $k)), ([int]($src.Height * $k))
     $g = [System.Drawing.Graphics]::FromImage($dst); $g.InterpolationMode = 'HighQualityBicubic'; $g.DrawImage($src, 0, 0, $dst.Width, $dst.Height)
     $dst.Save("$PWD\preview.jpg", [System.Drawing.Imaging.ImageFormat]::Jpeg); $g.Dispose(); $dst.Dispose(); $src.Dispose()
     ```
   - Linux: ImageMagick (`convert <file> -resize '640x640>' preview.jpg`) or Pillow.
   Make the preview outside `~/Legevio/`, and delete it once it is sent. When you cannot make one, add the file without it.
4. `add_local_file` with the project, the `name`, `mimeType`, exact `sizeBytes` and `sha256` of the original and, when you made one, `preview` with its `mimeType` and `sizeBytes`. It returns the `fileId` for the card.
5. With a preview, send it to `previewUpload.uploadUrl` with one PUT and exactly the headers the answer lists (`curl.exe` in Windows PowerShell):
   `curl -sS -T preview.jpg -H "Content-Type: image/jpeg" -H "x-amz-acl: private" "<uploadUrl>"`
   The address is a secret for that one upload: do not print it. Then `add_local_preview` with the `fileId` and `uploadId`. A refusal says what to change; a file without a preview gets one later when you call `add_local_file` again with the same `name`, `sha256` and a `preview`.

### In a team project: Google Drive

1. It must be at most 20 MB. Export a smaller copy if it is not.
2. `start_file_upload` with the project, the `name` people should see (with its extension), the `mimeType` and the exact `sizeBytes` of the file.
3. Send the file to the `uploadUrl` it returns, with one PUT and the same content type, and no Authorization header:
   `curl -sS -T "<path>" -H "Content-Type: <mimeType>" "<uploadUrl>"` (in Windows PowerShell: `curl.exe`).
   The address is a secret for that one file: do not print it. Google Drive answers with JSON that has the file's `id`.
4. `add_file` with that id as `driveFileId`. It returns the `fileId` for the card, and `hasPreview`.
5. `hasPreview: false` means Google Drive had not made its small picture yet. Wait a few seconds and call `add_file` again with the same `driveFileId`: nothing is doubled, and the preview is stored.

When a tool answers that Google Drive is not connected, tell the person: in Legevio open **Memory & files**, **Add files**, **From Google Drive**, and connect. Then go on.

## 3. Plan the layout

- **Group by flow.** One row per flow, left to right in the order a person walks through it. With no flows, a grid of up to eight screens in a row, ordered by name.
- **Windows with variants and states.** When one window comes in several variants (pages, tiers, tabs) and several states (collected, premium open, order preview), give it a block of rows: one row per state, one column per variant, so the same variant stays in one column down the block. Keep the blocks of one area of the product together.
- **Width 640** unless the person asked for another. The stored preview is about 640 px wide, so a wider card looks soft.
- **Leave room.** A card is taller than its picture by about 160 (its header, title and status lines), and far out the sheet writes each card's name above it. Step columns by the width plus 80. Step rows by the picture's height at that width plus 320: for a 16:9 picture at 640 that is 720 across and 680 down. Start at x 80, y 80. On a sheet that already has cards, start below the lowest one.
- **Title** each screen with its name as a person would say it ("Main menu"), not the file name. On a sheet of many screens, name them as a path, widest part first: "Area / Window / State", such as "Webshop / Keeper's Vault / Order preview". The sheet's **Contents** list files the screens under the first part and finds them by any part, so use the same words for the same area every time. Put a short note in the text only when it adds something.
- **Arrows** go from the screen a person leaves to the screen they reach; label each with the action ("Play", "Back"). Leave out arrows you would have to guess. Every arrow ends in an arrowhead, and the arrows of the card a person selects are drawn bright, so a sheet can carry many.
- **Spots.** When the person asked for arrows from buttons, or for screens they can click through, start each such arrow at its button (see "Start an arrow at a button" below).
- Leave the height out for a screen: it follows the picture.

## 4. Write

`update_board`, with a stable `idempotencyKey`:

- A new sheet: `newSheetTitle`. An existing sheet: its `sheetId` and the `expectedRevision` from your read.
- Give each new card a `ref` and point the arrows of the same call at those refs. The reply returns the id each ref got.
- To move or rename a card, pass its `id` and only the fields that change.
- A call takes up to 100 cards and 200 arrows; a sheet holds 300 cards. For more, send several calls: each next one uses the revision the previous reply returned and its own key. Past 300, start a second sheet.
- If the revision no longer matches, the person changed the sheet: read it again, keep their changes, and send with a new key.

### Start an arrow at a button

An arrow that leaves a screen can start at the spot a person presses. Pass `fromSpot` on the arrow:

```json
{ "from": "menu", "to": "hud", "label": "Play", "fromSpot": { "x": 0.5, "y": 0.62 } }
```

- **Coordinates.** `x` and `y` are fractions of the whole picture from its top left corner, from 0 to 1: `x` = pixels from the left edge / picture width, `y` = pixels from the top edge / picture height. Aim at the middle of the button. A button at 320, 450 in a 1280 x 720 picture is `{ "x": 0.25, "y": 0.625 }`. The fractions hold at any card width.
- **Look first.** Open the picture and find the button before you place a spot. Never guess a button's place from the screen's name. When you cannot see the picture, leave `fromSpot` out and say so.
- **Only from a screen.** The card the arrow leaves must show a picture file of this project. From any other card `fromSpot` is refused, and nothing in that call is written.
- **One spot per pair.** There is one arrow from a screen to each other card, and it has one spot. Two buttons that lead to the same screen share that arrow: place the spot on the main one and name the other in the label.
- **Move, keep, remove.** For an arrow that is already there, send the same `from` and `to` (the cards' ids): a new `fromSpot` moves the spot; leaving `fromSpot` out keeps it, so a call that only changes a label loses nothing; `"fromSpot": null` removes it.
- **Arrows alone are a full call.** No cards are needed. Like every write to an existing sheet it carries the sheet's latest `expectedRevision`, and each correction its own new `idempotencyKey`: a key already used with other contents is refused.
- **Read back.** `get_board` returns each arrow's `fromSpot`. After a screen's picture was replaced (another file on the card, or a new version of the picture), look at the new picture and move or remove its spots: they still point at the old layout.
- **What the person sees.** A dot on the picture with the arrow running from it. Under **View screen** the screen opens large and a click on the dot goes to the screen the arrow leads to. Where a picture has no preview the arrow starts at the card's edge, and the link is still in the viewer's list.

## 5. Tell the person

In a few lines:

- the sheet's name, how many screens and arrows you placed, and how they are grouped;
- how many arrows start at a button, and that **View screen** on a screen lets them click through;
- the pictures you added, by name, and where they are (this computer or their Google Drive);
- the pictures that have no preview yet, and how to give them one;
- where to look: **Planning**, the sheet in the sheet list, then **fit** at the bottom left to see all of it; **Contents** lists the screens by name and goes to one.

If the person says the cards are not there, read the sheet with `get_board`. If they are missing, the person kept their own version of the sheet when Legevio asked: send the cards again with a new `idempotencyKey`.
