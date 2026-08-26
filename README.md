![version](https://img.shields.io/badge/version-17%2B-3E8B93)
![platform](https://img.shields.io/static/v1?label=platform&message=mac-intel%20|%20mac-arm%20|%20win-64&color=blue)
[![license](https://img.shields.io/github/license/miyako/4d-plugin-podofo)](LICENSE)
![downloads](https://img.shields.io/github/downloads/miyako/4d-plugin-podofo/total)

# 4d-plugin-podofo

PDF tools for 4D, built on [PoDoFo 0.9.6](http://podofo.sourceforge.net). The plugin reads and writes AcroForm fields and annotations, draws static text and stamp images onto pages, and applies detached (PAdES-style) digital signatures using OpenSSL — all through three commands that take a single 4D object as input and return a single 4D object as output.

| Command | Returns | Purpose |
|---|---|---|
| [`podofo_get_form`](#podofo_get_form) | `Object` | Inspect a PDF: page geometry, annotations, and form fields. |
| [`podofo_set_form`](#podofo_set_form) | `Object` | Create/update form fields and annotations, draw static text, resize/rotate pages. |
| [`podofo_sign_document`](#podofo_sign_document) | `Object` | Apply a digital signature (new or existing signature field) to a PDF. |

**Platforms:** macOS (Intel & Apple Silicon), Windows x64.

---

## Requirements & platform notes

- All three commands take **exactly one mandatory parameter**: a single `Object` describing the request. There is no multi-parameter form.
- Input can be given **either** as a file path (`in` as text) **or** as an in-memory `Picture` (`in` as a `Picture` containing PDF bytes) — see [Input modes](#input-modes) below. Which one you use changes what `out` means.
- **Failure is mostly silent, not a 4D error.** These commands never raise a 4D runtime error. On failure they return an object with `error` / `errorDescription` / `errorMessage` — or, in some cases (see the two bullets below), return an object with none of those and simply did nothing. Always check the returned object; don't assume success because no error was thrown.
- **`podofo_set_form` and `podofo_sign_document` silently do nothing if `in` and `out` resolve to the exact same file path.** Compare the paths yourself before calling if there's any chance they could match.
- **Signing with `certFile`/`keyFile` (as opposed to inline `cert`/`key` PEM text) is broken in this build:** the command returns successfully with no `error` set, but no signature is applied and the output is unchanged. Use the inline `cert`/`key` string form instead until this is fixed. See [Error handling & troubleshooting](#error-handling--troubleshooting).
- `password` (the PDF's own open/owner password, if any) is accepted by all three commands as plain text.
- **On Windows**, all paths are converted from UTF-8 to UTF-16 before use, so non-ASCII paths are supported. **On macOS**, an HFS-style path is silently normalized to POSIX style if one is passed in — you don't need to worry about which style you pass.
- Coordinates (`x`, `y`, `width`, `height`) are in PDF points (1/72 inch) by default, with the origin at the **top-left** of the page (the plugin flips the coordinate system for you — see each command's Description). Add a `unit` property (`"mm"` or `"in"`) alongside any rect to use millimeters or inches instead.

---

## Input modes

Every command reads its source PDF from the request object's `in` property, in one of two ways:

- **File path** (`in` is Text): the command reads (and, for `podofo_set_form`/`podofo_sign_document`, writes) directly on disk. Pass `out` (Text) to write a different file; omit it to overwrite `in` in place.
- **In-memory `Picture`** (`in` is a `Picture` containing PDF bytes, e.g. from `READ PICTURE FILE`): nothing touches disk. For `podofo_set_form`/`podofo_sign_document`, the modified PDF comes back as a `Picture` in `out` **on the object the command returns** — not on the request object, and any `out` you set on the request object is ignored in this mode.

`podofo_get_form` only ever reads — there's no `out` concept for it either way.

---

## podofo_get_form

### Syntax

```4d
$result:=podofo_get_form ($params)  // $params, $result : Object
```

| Parameter | Type | Description |
|---|---|---|
| `params` | Object | Request object. See below. |
| Result | Object | `{ pages: Collection }`, plus `error`/`errorDescription`/`errorMessage` on failure. |

**`params` properties:**

| Property | Type | Description |
|---|---|---|
| `in` | Text or Picture | **Mandatory.** PDF file path, or a `Picture` holding PDF bytes (see [Input modes](#input-modes)). |
| `password` | Text | Optional. PDF password, if the document is encrypted. |

### Description

Loads the PDF and, for every page, returns page geometry plus every annotation and every AcroForm field found on that page. Nothing is written back — this is read-only.

Each element of the returned `pages` collection has:

| Property | Type | Description |
|---|---|---|
| `pageNumber` | Number | 1-based page number. |
| `rotation` | Number | Page rotation in degrees, as stored in the PDF (`0`/`90`/`180`/`270`). |
| `rect` | Object | `{ media, crop, trim, bleed, art }`, each `{ left, bottom, width, height }` in points. |
| `annotation` | Collection | One object per annotation on the page (see below). |
| `fields` | Collection | One object per AcroForm field on the page (see below). |

**Annotation objects** always include `type` (one of `text`, `link`, `freeText`, `line`, `square`, `circle`, `polygon`, `polyLine`, `highlight`, `underline`, `squiggly`, `strikeOut`, `stamp`, `caret`, `ink`, `popup`, `fileAttachement` *(sic — matches PoDoFo's own spelling)*, `sound`, `movie`, `widget`, `screen`, `printerMark`, `trapNet`, `watermark`, `3D`, `richMedia`, `webMedia`, or `unknown`), plus:

| Property | Type | Description |
|---|---|---|
| `x`, `y`, `width`, `height` | Number | Position/size in points, `y` measured from the top of the page. |
| `open` | Boolean | Whether the annotation's popup is open. |
| `color` | Null, Number, or Object | `Null` if transparent; a `Number` (0–1 gray) for a monochrome color; `{r,g,b}` for RGB; `{c,m,y,k}` for CMYK — shape depends on how many color components the PDF stores. |
| `action` | Text | Present only if the annotation has an action attached: one of `goTo`, `goToR`, `goToE`, `launch`, `thread`, `URI`, `sound`, `movie`, `hide`, `named`, `submitForm`, `resetForm`, `importData`, `script`, `setOCGState`, `rendition`, `trans`, `goTo3DView`, `richMediaExecute`. |
| `URI` | Text | Present only when `action` is `"URI"`. |
| `script` | Text | Present only when `action` is `"script"` (JavaScript source). |

**Field objects** always include `type` (`textField`, `checkBox`, `radioButton`, `pushButton`, `comboBox`, `listBox`, `signature`, or `unknown`), all the annotation properties above (a field's widget annotation is reported the same way), plus:

| Property | Type | Description |
|---|---|---|
| `fieldName` | Text | The field's fully-qualified name. |
| `alternateName` | Text | The field's tooltip/alternate name. |
| `isReadOnly`, `isRequired` | Boolean | Field flags. |
| `highlightingMode` | Text | `none`, `invert`, `invertOutline`, `push`, or `unknown`. |
| *(textField)* `value` | Text | Current text value. |
| *(textField)* `maxLen` | Number | Max length, or `0`/unset for unlimited. |
| *(textField)* `isMultiLine`, `isPasswordField`, `isFileField`, `isSpellcheckingEnabled`, `isScrollBarsEnabled`, `isCombs`, `isRichText` | Boolean | Text field flags. |
| *(checkBox)* `caption`, `isChecked` | Text, Boolean | Checkbox label and state. |
| *(radioButton)* `caption` | Text | Button label. |
| *(pushButton)* `captions` | Object | `{ normal, rollover, alternate }`. |
| *(comboBox/listBox)* `items` | Collection | `{ displayText, value }` per entry. |
| *(comboBox/listBox)* `currentItem` | Number | 0-based selected index. |
| *(comboBox/listBox)* `isMultiSelect`, `isCommitOnSelectionChange`, `isSorted`, `isSpellcheckingEnabled` | Boolean | List field flags. |
| *(comboBox only)* `isEditable` | Boolean | Whether the user can type a value not in the list. |

### Example

From the plugin's own test method (`TEST_get.4dm`):

```4d
$params:=New object
$params.in:=Folder(fk resources folder).file("fields.pdf").platformPath

/*

mandatory : in
optional  : password

*/

$status:=podofo_get_form ($params)

$result:=JSON Stringify($status; *)
SET TEXT TO PASTEBOARD($result)

/*

alternatively, pass a picture

*/

CLEAR VARIABLE($status)
READ PICTURE FILE($params.in; $PDF)
$params.in:=$PDF

$status:=podofo_get_form ($params)
```

Reading fields into a simple name→value lookup:

```4d
$params:=New object
$params.in:=Folder(fk resources folder).file("acroform.pdf").platformPath
$status:=podofo_get_form ($params)

If ($status.error=Null)
	$values:=New object
	For each ($page; $status.pages)
		For each ($field; $page.fields)
			$values[$field.fieldName]:=$field.value  // undefined for non-text fields
		End for each 
	End for each 
Else 
	ALERT($status.errorMessage)
End if 
```

---

## podofo_set_form

### Syntax

```4d
$result:=podofo_set_form ($params)  // $params, $result : Object
```

| Parameter | Type | Description |
|---|---|---|
| `params` | Object | Request object. See below. |
| Result | Object | `{ out: Picture }` when input was a `Picture`; empty object on success when input was a file path (the file is written/updated in place); `error`/`errorDescription`/`errorMessage` on failure. |

**`params` properties:**

| Property | Type | Description |
|---|---|---|
| `in` | Text or Picture | **Mandatory.** PDF file path, or a `Picture` holding PDF bytes. |
| `pages` | Collection | **Mandatory** to change anything (an empty/absent collection is a no-op that just re-saves the PDF unchanged). One object per page to modify — see below. Extra entries beyond the PDF's real page count are ignored; pages beyond `pages.length` are left untouched. |
| `out` | Text | Optional (file-path mode only). Output file path. **If omitted, `in` is overwritten in place.** Ignored/not applicable in picture mode — the result comes back via `out` on the *returned* object instead. |
| `password` | Text | Optional. PDF password, if the document is encrypted. |

**Each `pages[]` entry:**

| Property | Type | Description |
|---|---|---|
| `rotation` | Number | Optional. Sets page rotation in degrees. |
| `width`, `height` | Number | Optional. Resizes the page (points, or per `unit`). |
| `fields` | Collection | Optional. Fields to create or update — see below. |
| `annotation` | Collection | Optional. Annotations to add — see below. |
| `text` | Collection | Optional. Static text to draw onto the page. |

**Field entry (`pages[].fields[]`)** — matched to an existing field by `fieldName`; if no field with that name exists on the page, a new one is created:

| Property | Type | Description |
|---|---|---|
| `type` | Text | **Mandatory.** One of `textField`, `checkBox`, `radioButton`, `pushButton`, `comboBox`, `listBox`. |
| `fieldName` | Text | **Mandatory.** Field name; also the lookup key for updating an existing field. |
| `x`, `y`, `width`, `height` | Number | **Mandatory.** Rect in points (or per `unit`); `y` is measured from the top of the page. |
| `unit` | Text | Optional. `"mm"` or `"in"` — applies to this field's `x`/`y`/`width`/`height` only. |
| `alternateName` | Text | Optional. Tooltip text. |
| `isReadOnly`, `isRequired` | Boolean | Optional field flags. |
| `highlightingMode` | Text | Optional. `none`, `invert`, `invertOutline`, or `push`. |
| `color` | Null, Number, or Object | Optional. Text/foreground color — `Null` for transparent, `Number` (0–1) for gray, `{r,g,b}`, or `{c,m,y,k}`. |
| `borderColor`, `backgroundColor` | Null, Number, or Object | Optional, same shapes as `color`. |
| `font` | Text | Optional. Font name; empty string or omitted falls back to Arial. Only Latin glyphs are confirmed working (see caveats). |
| `fontSize` | Number | Optional. |
| `action` | Text | Optional. `link` (with `URI`), `submit`, `reset`, or `script` (with `script`). |
| `URI` | Text | Required if `action` is `"link"`. |
| `script` | Text | Required if `action` is `"script"` (JavaScript source; documented in the source as unverified/"probably not working"). |
| `events` | Collection | Optional, used with `action`. Each entry is `{ event }` where `event` is one of `mouseEnter`, `mouseLeave`, `mouseDown`, `mouseUp`, `focusEnter`, `focusLeave`. |
| *(textField)* `value` | Text | Text content. |
| *(textField)* `maxLen` | Number | Max length; `-1`/omitted = unlimited. |
| *(textField)* `isMultiLine`, `isPasswordField`, `isFileField`, `isSpellcheckingEnabled`, `isScrollBarsEnabled`, `isRichText` | Boolean | Optional flags. |
| *(textField)* `isCombs` | Boolean | Optional. Evenly-spaced "comb" character boxes; requires `maxLen > 0` to have any effect. |
| *(checkBox)* `isChecked` | Boolean | Optional. |
| *(checkBox)* `icon` | Picture or Text | Optional. Custom icon: a `Picture` (PNG or JPEG), or a text file path to a PNG/JPEG/TIFF. |
| *(pushButton)* `caption` | Text | Button label. |
| *(pushButton)* `captions` | Object | Optional, alternative to `caption`: `{ normal, rollover, alternate }`. |
| *(comboBox/listBox)* `items` | Collection | `{ value, displayText }` per entry. Setting `items` replaces the field's entire item list. |
| *(comboBox/listBox)* `currentItem` | Number | 0-based selected index. |
| *(comboBox/listBox)* `isMultiSelect`, `isCommitOnSelectionChange`, `isSorted`, `isSpellcheckingEnabled` | Boolean | Optional flags. |
| *(comboBox only)* `isEditable` | Boolean | Optional. |

**Annotation entry (`pages[].annotation[]`)** — always creates a new annotation (there is no update-by-name matching, unlike fields):

| Property | Type | Description |
|---|---|---|
| `type` | Text | **Mandatory.** `text` (free-text annotation), `stamp` (image), or `link`. |
| `x`, `y`, `width`, `height` | Number | **Mandatory.** Rect, same convention as fields. |
| `unit` | Text | Optional. `"mm"` or `"in"`. |
| `title` | Text | Optional. |
| `open` | Boolean | Optional. |
| `color` | Null, Number, or Object | Optional. |
| *(type `text`)* `value` | Text | **Mandatory** for the annotation to be created — an empty/absent `value` means nothing is inserted. |
| *(type `text`)* `font`, `fontSize` | Text, Number | Optional. |
| *(type `stamp`)* `icon` | Picture or Text | **Mandatory** for the annotation to be created (see caveat below — the key is `icon`, not `path`). A `Picture` (PNG/JPEG) or a text file path to a PNG/JPEG/TIFF. |
| *(type `link`)* `URI` | Text | **Mandatory** for the annotation to be created. |

**Text entry (`pages[].text[]`)** — draws static, non-editable text directly onto the page (not a form field):

| Property | Type | Description |
|---|---|---|
| `x`, `y` | Number | **Mandatory.** Position in points; `y` is the text baseline, measured from the top of the page. |
| `value` | Text | **Mandatory.** |
| `font` | Text | Optional. Falls back to Arial. |
| `fontSize` | Number | Optional. |
| `color` | Object | Optional, `{r,g,b}` or `{c,m,y,k}`. |
| `halign` | Text | Optional. `left` (default), `right`, or `center`. Requires `width` to have any effect. |
| `valign` | Text | Optional. Requires `height` to have any effect (e.g. `bottom`). |
| `width`, `height` | Number | Optional, used with `halign`/`valign`. |

### Description

For each page listed in `pages`, applies rotation/resize, then processes `fields`, `annotation`, and `text` in that order. Fields are matched to existing AcroForm fields **by `fieldName` on that specific page** — a match updates the field's rect and properties in place; no match creates a brand-new field of the requested `type` at the given rect. Annotations and static text are always appended, never matched to existing content.

If `in` is a file path: pass `out` to write a new file, or omit it to overwrite `in`. If `in` is a `Picture`, the modified PDF bytes come back as `out` on the **returned** object — nothing is written to disk, and the `out` property on the request object is not used in this mode.

### Example

From the plugin's own test method (`TEST_set.4dm`), trimmed to the parts confirmed working (the file also exercises `submit`/`script` actions the author's own comments mark as untested):

```4d
$params:=New object
$params.in:=Folder(fk resources folder).file("blank.pdf").platformPath
$params.out:=Folder(fk desktop folder).file("test.pdf").platformPath

/*

mandatory : in, pages
optional  : password, out

if out is not passed, in (file) is updated
if in is picture, out (picture) is returned 

*/

$params.pages:=New collection
$params.pages[0]:=New object

$params.pages[0].fields:=New collection
$params.pages[0].fields[0]:=New object
$params.pages[0].fields[0].type:="textField"
$params.pages[0].fields[0].width:=400
$params.pages[0].fields[0].height:=30
$params.pages[0].fields[0].x:=100
$params.pages[0].fields[0].y:=20
$params.pages[0].fields[0].value:="Enter your name here"
$params.pages[0].fields[0].maxLen:=-1
$params.pages[0].fields[0].fieldName:="name"
$params.pages[0].fields[0].fontSize:=20

// check box with a custom icon
C_PICTURE($icon)
$iconFile:=Folder(fk resources folder).file("4D.png").platformPath
READ PICTURE FILE($iconFile; $icon)

$params.pages[0].fields[1]:=New object
$params.pages[0].fields[1].type:="checkBox"
$params.pages[0].fields[1].width:=240
$params.pages[0].fields[1].height:=30
$params.pages[0].fields[1].x:=100
$params.pages[0].fields[1].y:=80
$params.pages[0].fields[1].isChecked:=True
$params.pages[0].fields[1].icon:=$icon
$params.pages[0].fields[1].fieldName:="check-icon"

// combo box
$params.pages[0].fields[2]:=New object
$params.pages[0].fields[2].type:="comboBox"
$params.pages[0].fields[2].width:=240
$params.pages[0].fields[2].height:=30
$params.pages[0].fields[2].x:=100
$params.pages[0].fields[2].y:=200
$params.pages[0].fields[2].isEditable:=True
$params.pages[0].fields[2].currentItem:=1  //0-based
$params.pages[0].fields[2].items:=New collection
$params.pages[0].fields[2].items[0]:=New object("value"; "1"; "displayText"; "value 1")
$params.pages[0].fields[2].items[1]:=New object("value"; "2"; "displayText"; "value 2")
$params.pages[0].fields[2].fieldName:="combo"

$status:=podofo_set_form ($params)

If (Is Windows)
	OPEN URL($params.out; "Edge")
Else 
	OPEN URL($params.out)
End if 
```

Resizing and rotating a page, and drawing a stamp image with the correct property (`icon`, per the source — not `path`, which some of the plugin's own sample files use and which this build ignores):

```4d
$params:=New object
$params.in:=Folder(fk resources folder).file("test.pdf").platformPath
$params.out:=Folder(fk desktop folder).file("stamped.pdf").platformPath

$params.pages:=New collection
$params.pages[0]:=New object
$params.pages[0].rotation:=0
$params.pages[0].annotation:=New collection

C_PICTURE($stamp)
READ PICTURE FILE(Folder(fk resources folder).file("4D.png").platformPath; $stamp)

$params.pages[0].annotation[0]:=New object
$params.pages[0].annotation[0].type:="stamp"
$params.pages[0].annotation[0].icon:=$stamp
$params.pages[0].annotation[0].x:=290
$params.pages[0].annotation[0].y:=30
$params.pages[0].annotation[0].width:=64
$params.pages[0].annotation[0].height:=64

$status:=podofo_set_form ($params)
```

---

## podofo_sign_document

### Syntax

```4d
$result:=podofo_sign_document ($params)  // $params, $result : Object
```

| Parameter | Type | Description |
|---|---|---|
| `params` | Object | Request object. See below. |
| Result | Object | `{ out: Picture }` when input was a `Picture`; empty object on success when input was a file path; `error`/`errorDescription`/`errorMessage` on failure. |

**`params` properties:**

| Property | Type | Description |
|---|---|---|
| `in` | Text or Picture | **Mandatory.** PDF file path, or a `Picture` holding PDF bytes. |
| `out` | Text | Optional (file-path mode only). Output path; if omitted, `in` is overwritten in place. |
| `password` | Text | Optional. PDF open password. |
| `cert` | Text | Certificate as inline PEM text. **Use this, not `certFile` — see the caveat below.** |
| `key` | Text | Private key as inline PEM text. **Use this, not `keyFile` — see the caveat below.** |
| `certFile` | Text | ⚠️ Currently non-functional in this build — see [Error handling](#error-handling--troubleshooting). Path to a PEM certificate file. |
| `keyFile` | Text | ⚠️ Currently non-functional in this build — see [Error handling](#error-handling--troubleshooting). Path to a PEM private key file. |
| `keyPassword` | Text | Optional. Password protecting the private key. |
| `reason` | Text | Optional. Signature reason, shown in PDF viewers. |
| `location` | Text | Optional. Signature location string. |
| `certification` | Text | Optional. Any combination of the substrings `noPerms`, `formFill`, `annotations` — sets the corresponding MDP (certification) permission on the document. |
| `field` | Text | Optional. Name of an existing signature field to sign into. If omitted, a new field named `PodofoSignatureFieldN` is created. |
| `replace` | Boolean | Optional. If a field named `field` already exists and `replace` is not `true`, the command fails with an error instead of overwriting it. |
| `page` | Number | Optional. 1-based page to place a **new** signature field's widget on (ignored if `field` matches an existing field, since that field's own page is used). Defaults to page 1 if omitted/`0`. |
| `x`, `y`, `width`, `height` | Number | Optional, only relevant when creating a new signature field. Rect in points (or per `unit`); `y` measured from the top of the page. If `width` and `height` are both `0` (or omitted), the signature widget is invisible/hidden — the signature itself is still a valid, checkable digital signature either way. |
| `unit` | Text | Optional. `"mm"` or `"in"`. |
| `pages` | Collection | Optional. Same shape as `podofo_set_form`'s `pages[].text`/`pages[].annotation` — lets you stamp/draw onto the document as part of the same call, before it's signed. See `podofo_set_form` for the entry schema. |

### Description

Loads the PDF, ensures the AcroForm's `SigFlags` marks the document as containing signatures, optionally draws any `pages` text/annotations you supplied, then creates or reuses a signature field and applies a detached PKCS#7 signature computed from the `cert`/`key` pair. `min_signature_size` (the space reserved in the PDF for the signature bytes) is sized automatically from the certificate/key length.

Supply the certificate and key **either** as inline PEM text (`cert`/`key`) **or**, in principle, as file paths (`certFile`/`keyFile`) — but only the inline-text form actually triggers signing in this build (see the caveat below). `keyPassword` decrypts an encrypted private key either way.

If `in` and `out` (file-path mode) resolve to the same path, or if the source has no pages, the command does nothing and returns without setting `error`.

### Example

From the plugin's own test method (`TEST_signature.4dm`), using the working inline-PEM form:

```4d
$in:=Folder(fk resources folder).file("test.pdf")
$out:=Folder(fk desktop folder).file("TEST-signature.pdf")

$params:=New object
$params.in:=$in.platformPath
$params.out:=$out.platformPath

$params.reason:="I agree! 同意します"
$params.field:="signature"
$params.replace:=True  //creates new field if not found
$params.page:=1

$params.location:="どこかの国"
$params.certification:="noPerms"  //,formFill,annotations

/*
if width==0.0 and height==0.0, the signature object is hidden
the digital signature object is a transparent rect anyway
*/

$key:=Folder(fk resources folder).folder("rsa").file("key.pem")
$cert:=Folder(fk resources folder).folder("rsa").file("cert.pem")

/*
must keep the line delimiter!
*/
$params.key:=$key.getText("us-ascii"; Document unchanged)
$params.cert:=$cert.getText("us-ascii"; Document unchanged)

$status:=podofo_sign_document ($params)

OPEN URL($out.platformPath)
```

Signing a PDF held in memory (`Picture`) instead of on disk, adapted from `TEST_signature_mem.4dm`:

```4d
C_PICTURE($PDF)
READ PICTURE FILE(Folder(fk resources folder).file("test.pdf").platformPath; $PDF)

$params:=New object
$params.in:=$PDF
$params.reason:="I agree!"
$params.field:="signature"
$params.replace:=True
$params.page:=1

$params.key:=Folder(fk resources folder).folder("rsa").file("key.pem").getText("us-ascii"; Document unchanged)
$params.cert:=Folder(fk resources folder).folder("rsa").file("cert.pem").getText("us-ascii"; Document unchanged)

$status:=podofo_sign_document ($params)

If ($status.error=Null)
	WRITE PICTURE FILE(Folder(fk desktop folder).file("signed.pdf").platformPath; $status.out)
Else 
	ALERT($status.errorMessage)
End if 
```

---

## Error handling & troubleshooting

- **`podofo_sign_document` with `certFile`/`keyFile` silently does nothing.** In this build, file-based certificate/key loading is gated behind an internal check that's only ever satisfied by the inline `cert`/`key` string form — so a call using `certFile`/`keyFile` returns without an `error` and without signing anything. Switch to reading the PEM file's text yourself (e.g. `.getText("us-ascii"; Document unchanged)`, keeping line endings intact) and passing it as `cert`/`key`, as every working sample file does.
- **`in` equal to `out` is a silent no-op** for `podofo_set_form` and `podofo_sign_document` — nothing is written, nothing errors. Compare the two paths before calling if there's any doubt.
- **Stamp images use the `icon` property, not `path`.** Two of the plugin's own sample files (`TEST_signature.4dm`, `TEST_signature_mem.4dm`) set `.path` on a `stamp` annotation; the shipped plugin only reads `.icon`, so those particular stamps are silently skipped. Use `icon` (a `Picture`, or a text file path) as shown in `TEST_set.4dm`.
- **A `stamp` annotation or `checkBox` icon with no `icon` property is skipped entirely**, with no error — the same is true of a `text` annotation with no `value` and a `link` annotation with no `URI`: each of these three annotation types requires its one distinguishing property to actually be created.
- **Non-Latin glyphs in drawn text (`pages[].text[]`, button captions) are unreliable.** The plugin's own test comments note issues with, for example, Japanese text in text fields depending on font. Test with your target script/font combination before relying on it.
- **Custom embedded fonts (anything other than the Arial fallback) don't reliably show inside form field values** even though they do embed into the PDF, per the plugin's own test comments — expect this to work for static `text` drawn on the page more reliably than for editable field text.
- **A `replace:=False` (or omitted) signature request onto an existing `field` name fails with an error** rather than silently overwriting — check `error`/`errorMessage` and set `replace:=True` if overwriting is intended.
- Any PDF-library-level failure (bad password, corrupt file, missing page, PoDoFo/PAdES error) comes back as `error` (a numeric PoDoFo error code), `errorDescription`, and `errorMessage` on the returned object — always check these three rather than assuming success.
- Password-protected PDFs need `password` set **before** the document loads; an incorrect or missing password surfaces as a load error in the returned object.

---

## Quick reference

```4d
// inspect
$params:=New object
$params.in:=Folder(fk resources folder).file("form.pdf").platformPath
$status:=podofo_get_form ($params)

// fill/create fields, stamp, draw text
$params:=New object
$params.in:=Folder(fk resources folder).file("form.pdf").platformPath
$params.out:=Folder(fk desktop folder).file("filled.pdf").platformPath
$params.pages:=New collection
$params.pages[0]:=New object
$params.pages[0].fields:=New collection
$params.pages[0].fields[0]:=New object("type"; "textField"; "fieldName"; "name"; \
	"x"; 100; "y"; 20; "width"; 400; "height"; 30; "value"; "Jane Doe")
$status:=podofo_set_form ($params)

// sign (inline PEM — certFile/keyFile do not work in this build)
$params:=New object
$params.in:=Folder(fk desktop folder).file("filled.pdf").platformPath
$params.out:=Folder(fk desktop folder).file("signed.pdf").platformPath
$params.field:="signature"
$params.replace:=True
$params.cert:=Folder(fk resources folder).folder("rsa").file("cert.pem").getText("us-ascii"; Document unchanged)
$params.key:=Folder(fk resources folder).folder("rsa").file("key.pem").getText("us-ascii"; Document unchanged)
$status:=podofo_sign_document ($params)
```
