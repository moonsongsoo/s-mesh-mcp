# S-Mesh MCP tools

Generated from the live server's tool list (2027-01-01, 145 tools). Do not edit by hand.

## Connection and files

### `live_pages`

Your S-Mesh pages open now (https://s-mesh.com/home/, signed in as the token's account, Claude Control on): page id, device, view size, model, state, which one is the target.

_No parameters._

### `target`

Which of your open S-Mesh pages the other tools drive: latest (the most recently active, also the default when none was picked) or a page id from live_pages; none lets go of the page. Every change shows at once on that device; the page's top bar shows Claude while it is the target.

| Parameter | Type | |
|---|---|---|
| `page` (required) | string |  |

### `screenshot`

A picture (JPEG) of the 3D view on the target page as it is now. size: small (800 px wide, the default: quick to send and to read), medium (1200 px) or large (1600 px, for a report); quality 0.3 to 0.95 (default 0.75).

| Parameter | Type | |
|---|---|---|
| `size` | `small` · `medium` · `large` |  |
| `quality` | number |  |

### `batch`

Run several tools one after another in one call (fewer round trips): steps [{tool, args}], e.g. color, lines, view, then screenshot. Each step answers in the list (ok, result or error); pictures and files come after it. A failed step stops the rest unless keep_going is true. At most 30 steps; no batch inside a batch.

| Parameter | Type | |
|---|---|---|
| `steps` (required) | array of object |  |
| `keep_going` | boolean |  |

### `upload_file`

Hand a file (a k deck, an include, a STEP or a .smh / .cae3d) to S-Mesh, base64, in pieces for a big one: the first call (without upload) gives an upload id; send the next pieces with it; end: false on every piece but the last (default true). At most about 40 MB of file per call (for a bigger file use upload_url). Then pass "upload:<id>" as a path to open_files, include_add or open_results. Kept 10 minutes.

| Parameter | Type | |
|---|---|---|
| `name` (required) | string |  |
| `content_base64` (required) | string |  |
| `upload` | string |  |
| `end` | boolean |  |
| `path` | string | the file's full path on the computer it comes from (shown to the user when they tap the model's name; kept with the upload only) |

### `upload_url`

For a big file (a large k deck, a .zmh results file or d3plot of a run): an address to send the file to by plain HTTP PUT, so its bytes do not go through the conversation. Send it from the machine that has the file, e.g. curl -T <file> "<url>" (the answer gives the command); the address takes one file, once, within 10 minutes, up to 1 GB. Then pass "upload:<id>" as a path to open_files, include_add or open_results, as with upload_file.

| Parameter | Type | |
|---|---|---|
| `path` | string | the file's full path on the computer it is sent from (shown to the user when they tap the model's name; kept with the upload only) |
| `name` (required) | string | The file's name (its extension tells S-Mesh what it is) |

## S-Mesh commands

These run on the page chosen with `target` (the most recently active one by default). Parts are named by index, name, a name pattern with `*`, or `pid:<PID>`.

### `requests`

The account's requests to S-Mesh (Account → Requests…) with every message and S-Mesh's answers: id, category, subject, status (open, in_progress, answered, closed), unread (an answer not read yet). id: one request (marks its answers read).

| Parameter | Type | |
|---|---|---|
| `id` | integer |  |

### `send_request`

Send a request to S-Mesh, as Account → Requests… → New request, from the signed-in account, marked as sent via Claude; the page adds its facts (model, files, device, build, screen language). Use it when the user asks to report or request something to S-Mesh, and to report a bug in S-Mesh found while using it (tell the user what you sent). category: bug, feature, question, licence or other. subject: one line. text: for a bug, what was done (the commands and their arguments), what happened (the error or result, quoted), what was expected, and whether it happens again; for a feature, what and why. Written in the user's language or English. 20 new requests a day at most: add to an open one with request_reply when it is the same matter. Returns the request with its id.

| Parameter | Type | |
|---|---|---|
| `category` (required) | `bug` · `feature` · `question` · `licence` · `other` |  |
| `subject` (required) | string |  |
| `text` (required) | string |  |

### `request_reply`

Add a message to one of the account's requests (a closed one opens again), or close it (close: true), as in Account → Requests…; marked as sent via Claude.

| Parameter | Type | |
|---|---|---|
| `id` (required) | integer |  |
| `text` | string |  |
| `close` | boolean |  |

### `beep`

Play a short, simple chime (two quick rising notes) on the user's device, e.g. to tell the user that a longer piece of work is done. Nothing changes on the screen. The browser allows sound only after the user has touched or clicked the page once; until then (or with the device muted) the answer says played: false.

_No parameters._

### `align_normals`

Edit → Align Element Normals. Without seed: shows the shells of the parts (parts, or the selected parts) or every shell joined side by side to the elements (elements, or the selected elements; beams, spot welds and other 1D elements do not join) with the normal's side red and the other side blue, the rest of the model Glass, and waits for a tap on one of them. seed (a deck element number of those shown, or with parts / elements given: shown first then turned): every shown shell is made to run that element's way round (N1 N2 N3 N4 → N1 N4 N3 N2; a triangle N1 N3 N2) in the k file: across shared sides; where three or more shells meet on a side (a T) on only into the one bending least, the other faces after, agreeing across that side with the lowest-numbered shell; a piece joined to none: its normals on the seed's side on average. When nothing needs turning (all already one way), all are reversed. Deck Check runs after and is compared with the deck before (deck_check). Edit → Undo (undo) takes it back. off: true ends the showing (the Done button, Esc).

| Parameter | Type | |
|---|---|---|
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `elements` | array of integer | deck element numbers |
| `seed` | integer | the element whose way round the others take |
| `off` | boolean |  |

### `renumber`

Edit → Renumber: new numbers for what is selected on the page (or the numbers given), from start: the old numbers in increasing order get start, start + 1, …; a number another item of that kind holds is passed over. Elements keep their corner order (so their normals) as they were. Every card naming them changes too (elements and their nodes and parts, *PART's SECID / MID, sets and their items, contacts' set and part IDs, constraints, boundary conditions, loads, initial velocities, history outputs, airbags, rigid walls, dampings, coordinate systems by nodes, *MAT_ADD_); include offsets kept (the number written in a file is the deck number less its offset). kind: part / elem / node (with parts selected: those parts, their elements or their nodes; elements selected: those elements or their nodes; nodes selected: those nodes), mat / sec (the MAT / SECTION list rows whose parts are all selected), cid (the contact shown in the CONTACT list), set (the set shown in the SET list). numbers: the deck numbers to renumber instead of the selection (for set: of the shown set's type). The answer lists cards not read here that hold an old number (check). Edit → Undo (undo) takes it back. Save keeps it.

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `part` · `elem` · `node` · `mat` · `sec` · `cid` · `set` |  |
| `start` (required) | integer |  |
| `numbers` | array of integer |  |

### `create_elements_3d`

Edit → Create Elements → 3D…: each selected solid (a STEP part whose faces close) filled with 4-node tetrahedra at the element size, made on this device, in this order: 1. fillets whose elements would come out under the size (a radius under 1.93 x the size: fewer than 12 elements a turn) and chamfers narrower than the size taken out of the STEP solid without asking (Open CASCADE defeaturing; not_removed: those it could not fill, asked about below) and the solid checked (valid, BOP check, one closed solid, every edge on two faces, tolerances fixed, volume change), given as defeature (if that fails the solid is meshed as it is and defeature says why); 2. Netgen: the solid read with its CAD faces, every CAD line kept as element edges with nodes on it (sharp edges, a fillet's smooth borders, split lines and a closed face's seam alike), nothing made smaller than the size but where the solid itself is narrower or the user chose it (size_floor counts the tetrahedra under 0.8 × the size), the surface remeshed, on several processors where the browser allows (threads), then the volume filled and the elements improved; then needles (a side under 0.15 x the tetra's longest and 0.15 x the size) are collapsed into their neighbours, and the mesh is checked: every CAD edge kept as element sides, round faces (30° between neighbouring triangles, 12 or more round a hole; over 1 % of a face's pairs beyond it, or one beyond 36°, fails; worst_turn_deg; tips and the shapes left to the size apart), rows (sides that still cut straight across a curve where the row of nodes should go on), continuity (each inner triangle on two tetras, closed boundary, no node twice or unused, all volumes positive, the solid's volume, one piece), given as checks. Round shapes (holes, bosses, slot ends, domes, fillets that could not be taken out) too small to get 12 elements a turn at the size are asked about before anything is meshed: without round / round_each this returns needs_answer with their kinds, radii and counts and makes no mesh; ask the user and call again. The result is a part '<part> tetra <size> mm' (*SECTION_SOLID ELFORM 10) in its own k file added to the model's k deck (a new deck if none); the solid is hidden. Gives the counts, volume, sides and the worst shape (1 = regular tetrahedron). The mesh is shown on the page as soon as it is made; the checks run after that and never take it away. Edit → Undo (undo) takes it back. size: mm (ask the user). parts: the solids (default: the selected parts).

| Parameter | Type | |
|---|---|---|
| `size` (required) | number | element size, mm |
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `units` | `auto` · `t-mm-s` · `kg-mm-ms` · `g-mm-ms` · `kg-mm-s` · `kg-m-s` · `g-cm-us` · `lbf-in-s` | the units the new nodes and steel are written in; auto (default): the deck's, found from its own steel and aluminium cards. A note says when they were not recognised: then ask the user. size stays mm |
| `round` | `remove` · `finer` · `keep` | the user's answer for all the small round shapes: remove (taken out of the solid), finer (smaller elements just there, 12 or more a turn), keep (meshed at the element size as they are) |
| `round_each` | array of object | answers by shape: [{kind: 'hole', radius: 3.18, do: 'remove'}, …]; round for the rest |
| `wait` | boolean | false: answer at once and go on in the page; state's tetra then tells running, mesh_shown, and at the end made or error (use it for a fine mesh: over about 200,000 tetrahedra takes minutes) |

### `remesh`

Edit → Remesh…: the selected shell elements meshed again in place, in their own part, on this device (element selection mode: those; node mode: the elements of the selected nodes; part mode: every element of the parts). Elements that lie on a STEP surface of the model are meshed on that surface (its lines and points carry nodes, every new node is put on it and checked); the others on a smooth surface made from the elements, used for this only and gone afterwards. Create Elements → 2D's rules, worked to the limits of Element Quality (its window's, if open): several tries for a small patch, then the nodes of the elements still outside are moved. The elements around stay as they are and stay joined: sides they share are not divided, nodes other cards use stay. Sets that held all of the elements get the new ones. The new elements are selected; Edit → Undo (undo) takes it back. size: mm (default: the usual side of the parts' elements); elements / nodes: deck numbers, or parts, instead of the selection. Returns elements and those outside the limits before and after, nodes on the surface, elements left as they were where the size does not fit. If some stay outside, select more of the elements around them.

| Parameter | Type | |
|---|---|---|
| `size` | number | element size, mm |
| `elements` | array of integer |  |
| `nodes` | array of integer |  |
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `units` | `auto` · `t-mm-s` · `kg-mm-ms` · `g-mm-ms` · `kg-mm-s` · `kg-m-s` · `g-cm-us` · `lbf-in-s` | the units the new nodes and steel are written in; auto (default): the deck's, found from its own steel and aluminium cards. A note says when they were not recognised: then ask the user. size stays mm |

### `mid_surface`

Edit → Mid Surface: the mid surface of each selected thin solid (a STEP part whose faces close), made on this device: the faces a thickness apart are paired, one side of each pair moved half the thickness into the solid. Adds '<part> mid surface' (a surface) after it and hides the solid; Edit → Undo (undo) takes it back. parts: the solids (default: the selected parts).

| Parameter | Type | |
|---|---|---|
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |

### `smooth_more`

Smooth More (the window after Create Elements): more smoothing passes on the last mesh made (rule 9: free nodes moved within the surface while the sides and the shapes improve; border, flange, hole and bend lines stay). Gives the quality before and after; show the result and ask the user whether to smooth again. Edit → Undo (undo) takes it back. passes: at most this many (40).

| Parameter | Type | |
|---|---|---|
| `passes` | integer | at most this many passes (default 40) |
| `back` | boolean | instead: the nodes back where they were before the last smoothing (the window's Back to the smoothing before) |

### `create_elements`

Edit → Create Elements → 2D: shell elements on each selected surface (a STEP part whose faces do not close, or a mid surface) for the element size in mm, made on this device. The rules: holes the size cannot give six sides are closed with a node at their middle; faces narrower than the size and short lines are merged, fillets narrower than it made sharp; every feature line and line between faces carries nodes; two layers of the size round each hole; rows square to the shape's flow; quads first, triangles inside the faces; then the nodes are moved within the faces until the sides are near the size. The mesh goes into the same part as the geometry (the part's surface: the geometry button), with its own section (a mid surface's thickness; else 1 mm, then ask the user for the real one) and a steel material. On a part meshed before, its mesh is made again and its cards stay. Edit → Undo takes it back. info.mesh tells what was merged and closed

| Parameter | Type | |
|---|---|---|
| `size` (required) | number | element size, mm |
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `units` | `auto` · `t-mm-s` · `kg-mm-ms` · `g-mm-ms` · `kg-mm-s` · `kg-m-s` · `g-cm-us` · `lbf-in-s` | the units the new nodes and steel are written in; auto (default): the deck's, found from its own steel and aluminium cards. A note says when they were not recognised: then ask the user. size stays mm |

### `includes`

The include files of the k deck as a tree (2026-12-06): id, parent, the file name written in the deck, loaded (opened with the model), transform (*INCLUDE_TRANSFORM: TRANID and id offsets), parts (with their *PART card in that file), and focus: the file worked on (0 = the whole model).

_No parameters._

### `include_focus`

Work on one include file (its id from includes; with the files it includes): the other files' parts and the deck's are faint and see-through, and out of the list, finds, selection, show / hide, colours and Fit. id 0: the whole model again (the deck's icon). Also the file icon that opens and shuts the tree (open).

| Parameter | Type | |
|---|---|---|
| `id` | integer |  |
| `open` | boolean |  |

### `include_add`

Add include files the deck names but that were not opened (the dashed icons in the include tree): each is matched by its file name; one file with id takes the name of that include line. The deck is read again; colours, glass, steel, lines and hidden stay by PID.

| Parameter | Type | |
|---|---|---|
| `paths` (required) | array of string | Files: `"myfiles:<name>"` (My Files) or `"upload:<id>"` (from `upload_file` or `upload_url`) |
| `id` | integer |  |

### `part_list`

On a narrow screen (phone upright) the part list is a drawer under the view, shut at first: open or shut it (open: true / false; leave out to only ask). Elsewhere the list is always shown, beside the view: width sets its width in px (180 to 60 % of the window, at most 900; 280 at first), as dragging the line between the list and the view; Edit → Undo takes it back.

| Parameter | Type | |
|---|---|---|
| `open` | boolean |  |
| `width` | number |  |

### `parts`

List the parts of the open model: index, name, PID, hidden, selected, colour set by the user, glass, steel, feature / mesh lines, triangles; rigid_wall: a part lying on a *RIGIDWALL_PLANAR plane (never picked in the view, out of the turn's centre); not_whole: why a k part is not a whole part (no *PART card, or its MID / SECID names no *MAT / *SECTION; its row is in italics). Filter by name pattern (* = anything), by parts (the same names as the other commands: pid ranges, file: include files) and by state; page with offset / limit. brief: only index, PID, name and include file (up to 2000 a page); count: only how many.

| Parameter | Type | |
|---|---|---|
| `match` | string | Name pattern, * = anything (any case) |
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `only` | `all` · `selected` · `hidden` · `shown` |  |
| `offset` | integer |  |
| `limit` | integer |  |
| `brief` | boolean |  |
| `count` | boolean |  |

### `select`

Select parts (as a tap on a part in the view or its row in the part list). mode: set (only these, default), add, remove, toggle.

| Parameter | Type | |
|---|---|---|
| `parts` (required) | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `mode` | `set` · `add` · `remove` · `toggle` |  |

### `select_all`

Select all shown parts (hidden ones stay out), as Select All or Ctrl/Cmd+A.

_No parameters._

### `select_none`

Unselect all parts.

_No parameters._

### `hide`

Hide parts (as the eye in the part list: the selection stays). Undo with undo_hidden.

| Parameter | Type | |
|---|---|---|
| `parts` (required) | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |

### `delete_parts`

Delete parts from the model, as the context menu's (or the Edit menu's) Delete Parts (ask the user first; undo takes it back). In a k deck their *PART cards and elements are taken out of the k files with what hangs on them: the *MAT and *SECTION cards only they used, the spot weld beams (ELFORM 9 / *MAT_SPOTWELD) with an end on them (a weld part left empty goes too), *CONSTRAINED_SPOTWELD on their nodes, the nodes only they used (unless another card such as a constraint or a load names one); *SET_PART / _NODE / _SHELL / _SOLID / _BEAM / _SEGMENT lose those items. The deck is read again and a window on the page lists what else was deleted and which sets were updated (the answer gives the same). STEP parts leave the part list. Save (or Save to My Cloud) keeps the change.

| Parameter | Type | |
|---|---|---|
| `parts` (required) | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |

### `undo`

Undo the last Delete Parts (Edit → Undo, ⌘Z): the model as it was, the parts back with their colours and hidden state. Up to 10 deletes back; opening another model clears it.

_No parameters._

### `add_keyword`

Add keywords written as LS-DYNA text to the open k deck (Edit → Create Keyword…): one or more whole keyword blocks (10-column fields, or commas), put before *END of file (an include's name; default the main deck, or the include worked on). Not sure of a card: keyword_fields gives its fields and a template. The text is looked through first: spelling of the names, columns, values, number of cards, a curve's abscissa, numbers already taken (the next free one named), sets / curves / parts / materials / sections named that are nowhere. problems lists them with their line; when there is an error nothing is added unless force is true. fix: put right what has a plain fix (fixable in problems) before that; the answer has the text as added. check_only: only look, add nothing. After it the list the keyword belongs to is open at its row on the user's screen and shows where it acts, and deck_check compares Deck Check before and after. Numbers in the text are the file's own (an include's offsets are not in them). Edit → Undo (undo) takes it out.

| Parameter | Type | |
|---|---|---|
| `text` (required) | string |  |
| `file` | string |  |
| `fix` | boolean |  |
| `force` | boolean |  |
| `check_only` | boolean |  |

### `keyword_fields`

What an LS-DYNA keyword's cards hold, from PyDyna's description of the keywords: each card's fields with their column widths, types and defaults, and text ready to fill in (a $# line of names over each card) for add_keyword. Look here before writing a keyword you are not sure of. keyword: its name (with or without *). A wrong name: the names nearest to it. Defaults are PyDyna's; what a value means is in the LS-DYNA manual.

| Parameter | Type | |
|---|---|---|
| `keyword` (required) | string |  |

### `delete_keyword`

Delete keyword blocks from the model's k files: list bc (LOADS & BCs, indexes from loads_bcs), control (control_cards) misc (misc_cards; not *KEYWORD) or contact (contacts), by index or indexes; or mat / section by ids (numbers in the model, refs lists them), only those no *PART uses. For bc, mat, section and contact: when curves, tables or sets are used by no card but the deleted ones, nothing is deleted yet and the answer has needs_answer with their list: ask the user, then call again with related delete (they go too) or keep. The whole block goes, from its keyword line to the next keyword ("$" lines after its last card stay). entries: only these data lines of the one block (1 = its first), for keywords whose every line is an item of its own (*BOUNDARY_SPC_NODE / _SET, *LOAD_NODE_POINT / _SET, *LOAD_SEGMENT_SET, *LOAD_RIGID_BODY, *INITIAL_VELOCITY_NODE, *CONSTRAINED_SPOTWELD, _EXTRA_NODES_, _RIGID_BODIES, *ELEMENT_MASS, _DISCRETE, _SEATBELT_ACCELEROMETER). What the block named (sets, curves …) is kept: not_used_now lists those no card names any more; still_named_by and may_be_named_by list cards that name a deleted curve, box, coordinate system, parameter …. The user sees a window with the same. The indexes change after it: give all of one deletion at once. Edit → Undo (undo) takes it back.

| Parameter | Type | |
|---|---|---|
| `list` (required) | `bc` · `control` · `misc` · `contact` · `mat` · `section` |  |
| `index` | integer |  |
| `indexes` | array of integer |  |
| `ids` | array of integer |  |
| `related` | `delete` · `keep` | the user's answer about the curves and sets only the deleted cards use |
| `entries` | array of integer |  |

### `delete_elements`

Delete elements by their deck numbers (shells, solids, beams …), as Edit → Delete Elements in the element selection mode (ask the user first; undo takes it back). Their lines go out of the k files with the nodes only they used (unless another card names one); sets listing them (*SET_SHELL / _SOLID / _BEAM, node sets and segments on a node that goes) are updated, *CONSTRAINED_SPOTWELD on such a node goes. A part left without elements goes too (its *PART card, its place in part sets, the *MAT / *SECTION only it used). The deck is read again and the page shows what else went. Elements joined to the deleted ones that are now joined to nothing (no shared node, rigid part, rigid body, spot weld, joint or boundary condition; tied contacts are not looked at) come back as left_hanging, selected in the element mode with a note at the top of the view: tell the user, and ask before deleting them.

| Parameter | Type | |
|---|---|---|
| `elements` | array of integer |  |
| `nodes` | array of integer | Instead: every element that uses one of these nodes (deck numbers), as Delete Connected Elements in the node selection mode's context menu |

### `delete_report`

Close (show: false) or show again the window Delete Parts opened (what else was deleted, which sets were updated).

| Parameter | Type | |
|---|---|---|
| `show` | boolean |  |

### `show`

Show hidden parts again (as the eye in the part list).

| Parameter | Type | |
|---|---|---|
| `parts` (required) | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |

### `show_only`

Show these parts and hide all others (one undo step), as the context menu's Show Only.

| Parameter | Type | |
|---|---|---|
| `parts` (required) | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |

### `show_all`

Show all parts.

_No parameters._

### `hide_all`

Hide all parts (no button in the part list since 2026-12-05).

_No parameters._

### `invert_hidden`

Swap shown and hidden parts.

_No parameters._

### `undo_hidden`

Undo the last show or hide (up to 100 steps).

_No parameters._

### `color`

Colour parts as the colour balls and the context menu's Color: a hex colour (#rrggbb, the finish stays), or steel, glass, solid (glass off, colour stays), part_colors (each part its own colour, opaque), mat_colors / section_colors (each material / section its own colour: the parts of one MID / SECID alike; the last ball in the M / S list), or a ball name: white, grey, black, red, blue, yellow. Without parts: the selected (shown) parts, or all shown parts when none is selected.

| Parameter | Type | |
|---|---|---|
| `color` (required) | string |  |
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |

### `ball_color`

Give a plain colour ball (white, grey, black, red, blue, yellow) a colour of its own, as a 0.5 s press on the ball (kept for the account: setting.json); reset: its first colour. Then color with that ball name uses it. Without color / reset: the balls' colours now.

| Parameter | Type | |
|---|---|---|
| `ball` | `white` · `grey` · `black` · `red` · `blue` · `yellow` |  |
| `color` | string |  |
| `reset` | boolean |  |

### `symmetry`

View → Symmetry Copies (on by default): the rest of a symmetric model drawn as glass, the images of the model by the deck's symmetry planes (node sets held by *BOUNDARY_SPC_SET or _NODE in one translation only, the nodes in a plane square to it, the whole model on one side; one plane: a mirror copy, two planes at 360/N degrees: N − 1 copies). With results the copies move with them and show the contour, see-through. The turn's centre and Fit take the copies in; they are never picked. on omitted: only tells.

| Parameter | Type | |
|---|---|---|
| `on` | boolean |  |

### `geometry`

The STEP geometry (the surfaces read from STEP files, not finite elements) shown or hidden, as the geometry button left of the line buttons; element parts are not touched. on omitted: toggle. Without parts: the selected (shown) geometry parts, or all of them (the view's setting). Refused when the model has no geometry.

| Parameter | Type | |
|---|---|---|
| `on` | boolean |  |
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |

### `lines`

Feature lines (outlines, folds, part borders) or mesh lines (every element edge) on or off, as the two buttons beside the colour balls and View → Feature / Mesh Lines. on omitted: toggle. Without parts: the selected (shown) parts, or all parts (the view's setting).

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `feat` · `mesh` |  |
| `on` | boolean |  |
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |

### `presets`

The open model's view presets (up to 5, the numbers in the column above the colour balls): for each, when it was saved, how many parts it hides, its look and camera. Kept with the model in the account (every device that opens it has them).

_No parameters._

### `save_preset`

Keep the view as it is now as the next view preset (the + above the colour balls): each part's shown / hidden, colour, glass, steel and lines; Realistic / Basic, Solid / Translucent, perspective / orthographic, background, the view's lines; the camera. Up to 5.

_No parameters._

### `show_preset`

Show a view preset (a tap on its number above the colour balls): its hidden parts, colours, look and camera come back.

| Parameter | Type | |
|---|---|---|
| `n` (required) | integer |  |

### `delete_preset`

Delete a view preset (the − at the left of a tapped number); the ones above it move down a number.

| Parameter | Type | |
|---|---|---|
| `n` (required) | integer |  |

### `settings`

File → Settings → Visualization: gloss 0 (matte) … 50 (default) … 100 (glossy), glass_transparency 20 … 95 % (how see-through the Glass parts are, default 68), section_hidden_transparency 20 … 100 % (See-through transparency: the half a section does not show and the other parts of the contact and set views; default 90, 100 = not drawn; Glass parts do not follow it), perspective 10 … 75 (the field of view in degrees: how strong the perspective is, default 35; the model keeps its size on screen), lines_while_turning auto (feature lines only while the view moves when the shown parts' triangles at the coarser moving shapes are over this device's limit: 10 M on a computer, 3 M on a touch device; default), always or never (decided when a move starts, kept for the whole move; state.perf.motion shows the count and the limit), turn_about model (the shown parts' centre, default) or view (the view's centre), palette standard (the standard part colours) or vivid, mesh_line_color auto or #rrggbb (the mesh lines' colour; auto: dark on a light background, light on a dark one), mesh_line_width 1 … 4 px (default 1), result_only_parts (Settings → Post processing: the parts the results have and the model does not, a dummy, a barrier …) hide / glass (default: always Glass) / part (like the model's parts: contour, part colours), step_quality normal (default) / fine (a STEP's surfaces cut into about ten times the triangles: smoother, slower to open; an open STEP-only model is read again), language system (the device's, default) / en / ko / ja / zh / de / fr / es, theme (Settings → Appearance: the screen's panels and menus) system (the device's light / dark mode, default) / light / dark. Kept for the account (every model, every device). Give only what changes; the current values come back.

| Parameter | Type | |
|---|---|---|
| `gloss` | number |  |
| `glass_transparency` | number |  |
| `section_hidden_transparency` | number |  |
| `perspective` | number |  |
| `turn_about` | `model` · `view` |  |
| `lines_while_turning` | `auto` · `always` · `never` |  |
| `palette` | `standard` · `vivid` |  |
| `mesh_line_color` | string |  |
| `mesh_line_width` | number |  |
| `language` | `system` · `en` · `ko` · `ja` · `zh` · `de` · `fr` · `es` |  |
| `result_only_parts` | `hide` · `glass` · `part` |  |
| `step_quality` | `normal` · `fine` |  |
| `theme` | `system` · `light` · `dark` |  |
| `assembly_include` | `main` · `sub` | Settings → Assembly: a k deck added as an include (File → Add to Model as Include, open_files as_include) goes into a new main deck (main, default) or into the open deck (sub) |

### `debug_info`

View → Debug Info (admin and beta accounts): the readout left of the model's name, on or off (kept in this browser), and its numbers now: the page's JS memory (null where the browser does not tell it, as Safari), the model data held (counted while the page is not in use; null until then), graphics memory, undo steps, late_events (clicks, moves and keys that waited over 50 ms in the last 5 s), the longest wait in the last minute, work running or waiting, background workers, event listeners on the page. The memory of workers is not included. on omitted: only tells.

| Parameter | Type | |
|---|---|---|
| `on` | boolean |  |

### `select_within`

Select the elements within a radius (mm) of nodes, as Select Elements within a Radius in the node selection mode's context menu: every element of the shown parts with a node that near (solids inside and 1D elements too). About the selected nodes, or nodes (deck numbers), or a point [x,y,z] of the model. The selection mode becomes element; undo takes it back.

| Parameter | Type | |
|---|---|---|
| `radius` (required) | number |  |
| `nodes` | array of integer |  |
| `point` | array of number |  |

### `select_mode`

The selection mode (the button where the background colour's was, bottom left of the view): part (as always), element or node. Each step on carries the selection over: parts → their elements; elements → their nodes; nodes → the parts they are on. A jump (part → node) goes through the step between. In the element and node modes a tap on the model adds the element / node under it or takes a selected one away; taps here: points as [x, y] fractions of the view (0–1). No arguments: the mode and what is selected (elements by deck number per part, nodes with their number, parts and place). clear lets go of the selection (Esc), keep keeps it with its mode (V), restore brings the kept one back and its mode (W). Undo (Edit → Undo) takes back each change.

| Parameter | Type | |
|---|---|---|
| `mode` | `part` · `element` · `node` |  |
| `invert` | boolean | everything of the shown parts not selected instead, in the mode's kind (the context menu's Invert Selection); with delete_elements' selection it keeps only a region |
| `clear` | boolean | let go of the selection (Esc) |
| `keep` | boolean | keep the selection and its mode (V) |
| `restore` | boolean | the kept selection back, its mode too (W) |
| `taps` | array of array of number | [[x, y], …] fractions of the view to tap in the element / node mode |
| `max` | number |  |

### `tags`

List the tags on the model (pins with a note; 'user' = the user's, blue 1, 2 …; 'claude' = Claude's, orange C1, C2 …): id, label, by, on (what it marks: node, element — an element face, its corners given —, part, or coordinate: a fixed point of space on no part), text, part (name, PID), the deck's numbers as the tag's card shows them (node; element and its corner nodes; elements around a node), point (where its node, or the element's centre, is now), new (the user's tags not read yet; listing them marks them read). Also what is shown and whether Add Tag is waiting for a tap.

| Parameter | Type | |
|---|---|---|
| `by` | `all` · `user` · `claude` |  |

### `add_tag`

Put Claude's tag (orange C1, C2 …) on the model with a short note: at point [x, y, z] (the nearest node of the shown parts, or of `part`), or at a point of the view (x, y as fractions, 0,0 top left). on: what it marks — node (default: that node, a dot), element (the element face there: its outline is drawn) part (the whole part: its name shows before the note) or coordinate (exactly the point [x, y, z] given, in the model's coordinates, on no part; needs point). A tag on a node, element or part follows the model when results move it; one on a coordinate stays.

| Parameter | Type | |
|---|---|---|
| `text` | string |  |
| `on` | `node` · `element` · `part` · `coordinate` |  |
| `point` | array of number |  |
| `part` | string | Index, name or pid:<PID>: only that part's nodes |
| `x` | number |  |
| `y` | number |  |

### `edit_tag`

Change a tag's note (either person's tag), or move a tag on a coordinate to another point [x, y, z].

| Parameter | Type | |
|---|---|---|
| `id` (required) | string |  |
| `text` | string |  |
| `point` | array of number |  |

### `delete_tag`

Delete tags: by id or label ("3", "C2"), or all of one side (who: claude, user) or all.

| Parameter | Type | |
|---|---|---|
| `id` | string |  |
| `who` | `claude` · `user` · `all` |  |

### `show_tags`

Which tags are shown: all, user (the user's), claude (Claude's) or none; look_at: a tag id or label to look at (the camera turns to it, same distance); open: a tag's card (its part, node and element numbers), as a tap on the tag.

| Parameter | Type | |
|---|---|---|
| `show` | `all` · `user` · `claude` · `none` |  |
| `look_at` | string |  |
| `open` | string | A tag id or label whose card opens (the part, node and element numbers, as a tap on the tag); "": shut it |
| `select` | string | A tag id or label: the node, element or part it marks becomes the selection, the selection mode going with it (Select in the tag's card) |

### `tag_pick`

Add Tag as the person does it: the next tap on the model puts the user's tag there (on: false stops); kind: node, element or part (Tags → Tag on, kept in this browser), or coordinate: the window for x, y, z opens for the person to fill in. Without kind, Tag on follows the selection mode (select_mode), and when nodes / elements / parts are already selected in it, a tag goes on each of them at once (one Undo takes them away).

| Parameter | Type | |
|---|---|---|
| `on` | boolean |  |
| `kind` | `node` · `element` · `part` · `coordinate` |  |

### `compare_results`

Skills → Compare Runs: a second run's results (.zmh, .bin or a d3plot family) on the results open now (open_results first), at the nearest state in time. overlay (default true): the second run's parts drawn over the model in see-through orange. difference (default true): the contour 'Difference to <run>' (mm) = how far each node is from the same node of the other run (nodes that start at the same place; parts that differ show silver). paths left out: only change overlay / difference of the comparison open now. Returns the nodes matched and the largest difference with its state and time.

| Parameter | Type | |
|---|---|---|
| `paths` | array of string | Files: `"myfiles:<name>"` (My Files) or `"upload:<id>"` (from `upload_file` or `upload_url`) |
| `overlay` | boolean |  |
| `difference` | boolean |  |

### `compare_off`

Skills → Compare Runs → Stop comparing: the second run's overlay and its difference contour go away.

_No parameters._

### `measure`

Skills → Measure. kind distance (two points: the distance between their nearest shown nodes, a yellow line with its label) or point (one point: displacement, velocity or acceleration of its nearest node over time; quantity u, v or a; relative to the reference point when one is set). points: model points [[x,y,z], …] (as drawn), or pick true: the person taps them. With results open (2 states or more) the nodes follow the results and the answer has the curve over time [[t, value], …] with its max and min (an implicit run: over its step numbers); the curve shows in a panel on the view. Without arguments: the measurements so far.

| Parameter | Type | |
|---|---|---|
| `kind` | `distance` · `point` |  |
| `points` | array of array of number |  |
| `quantity` | `u` · `v` · `a` |  |
| `pick` | boolean |  |

### `measure_clear`

Skills → Measure → Clear measurements: the lines, labels and the curve go away.

_No parameters._

### `contact_forces`

Skills → Contact Forces: the contact forces of a run, read from its binout files (binout0000, binout0001 …; the rcforc data written by *DATABASE_RCFORC with BINARY output) in the browser. paths: the binout files (read once; left out: the ones read before). Returns each contact's CID, title, peak force (in the model's force unit) and its time, the largest first. component: resultant (default), x, y or z. cid: also that contact's curve [[t, F], …] (up to 300 points, peaks kept); it shows in a panel on the view and the contact on the model (C mode) when the deck has it.

| Parameter | Type | |
|---|---|---|
| `paths` | array of string | Files: `"myfiles:<name>"` (My Files) or `"upload:<id>"` (from `upload_file` or `upload_url`) |
| `component` | `resultant` · `x` · `y` · `z` |  |
| `cid` | integer |  |

### `contact_forces_off`

Skills → Contact Forces → Close: the forces read and their curve go away.

_No parameters._

### `deck_check`

Skills → Deck Check: checks the k deck (with its includes, offsets and transforms) before a run, in the browser. Finds: element nodes, *PART cards, SECID / MID cards and include files that are named but missing; node / element numbers and *PART cards used twice; zero-size and inverted elements, solids with a negative Jacobian corner, shells over the limits of aspect ratio, warpage and corner angles (limits standard or strict); contacts whose side names nothing; and each element's critical time step L / c (LS-DYNA's characteristic length; c from the material's RO, E, PR in the main deck's units; no TSSFAC, no mass scaling; rigid and rubber-like materials left out) with the smallest elements and parts. Returns each check (key, severity, count, its worst items: element, part, value, point). show: a check's key to put white dots on its places on the model (again: off); item: [key, n] to select that item's part and turn the view onto it.

| Parameter | Type | |
|---|---|---|
| `limits` | `standard` · `strict` |  |
| `show` | string |  |
| `item` | array of any |  |
| `again` | boolean |  |

### `deck_check_clear`

Skills → Deck Check → Clear: its list and white dots go away.

_No parameters._

### `element_quality`

Skills → Element Quality: the selected elements (none selected: those of the selected parts; nothing selected: of every shown part) against limits, at first the ones Create Elements → 2D meshes and smooths by: quad corners 45–135°, triangle corners 40–80°, warpage 15°, sides 0.5 to 1.6 × the element size, aspect 3. While its window is open it follows the selection: select or unselect parts or elements and the counts are theirs at once. The checked elements keep their part's colour, the others are see-through, those outside a limit white (solids inside: white dots). Give limits to change them (shown at once); size: the element size in mm (default: the mesh's, else the median side). go: a limit's worst element in view (again: the next). reset: the meshing defaults. close: the view and selection as before. Returns counts for each limit and its worst elements. Edit → Undo steps back.

| Parameter | Type | |
|---|---|---|
| `size` | number | element size, mm |
| `quad_min` | number | ° |
| `quad_max` | number | ° |
| `tri_min` | number | ° |
| `tri_max` | number | ° |
| `warp` | number | ° |
| `side_min` | number | × size |
| `side_max` | number | × size |
| `aspect` | number | longest / shortest side |
| `go` | `quad` · `tri` · `warp` · `short` · `long` · `aspect` |  |
| `reset` | boolean |  |
| `close` | boolean |  |

### `find_glass`

Skills → Find Glass: finds the glass parts (windshield, side and rear windows, sunroof glass …) among the shown parts, in the browser, from three signs: material (glass values RO about 2.5 t/m³, E about 70 GPa, PR 0.18–0.27 in any usual unit system, or a *MAT_…GLASS keyword), name (glass, windshield, windscreen, backlite …) and shape (a large smooth shell sheet without holes facing mostly one way; laminated glass, sheets lying on each other, counts as one more sign). Two signs: glass; one: maybe. paint (default true): the glass parts are painted Glass (maybe-parts are not); the glass parts are left selected. Returns each part found (index, pid, name, glass, signs, why, its material values and sheet). go: n to select the n-th part of the list and fit the view to it. Use this to find glass rather than names or material values alone.

| Parameter | Type | |
|---|---|---|
| `paint` | boolean |  |
| `go` | integer |  |
| `again` | boolean |  |

### `find_glass_clear`

Skills → Find Glass → Clear: its list goes away (the colours stay).

_No parameters._

### `mass`

Skills → Mass: the mass of the selected parts (none selected: every shown part), measured in the browser from the k deck: shells area × section thickness (T1–T4 mean) × RO (+ MAREA), solids volume × RO, beams length × area × RO (+ NSM; resultant / truss A, rectangle TS1 × TT1, tube, spot weld TS1), discrete beams VOL × RO, seat belts length × MPUL, *ELEMENT_MASS (with its part; one without a part, LS-DYNA's lumped mass, with the part its node is on) and *ELEMENT_MASS_PART (ADDMASS or FINMASS, the last one of a part counts); *PARAMETER / *PARAMETER_EXPRESSION values (&name) worked out; include FCTMAS / FCTLEN taken in. kg when the deck's density unit is recognised (t/mm³, kg/mm³, g/mm³, g/cm³, kg/m³ from steel-like RO), else the deck's own mass unit. Shown at the top right of the user's 3D view until the next action; gives the total, by kind, the centre of mass and the parts it could not count fully (missing). STEP parts have no material: not counted.

_No parameters._

### `make_bolt`

Skills → Bolt, Nut & Washer: a bolt with its nut and washers in 8-node solids, as new parts of the k deck (its own include file; a new deck if none; Edit → Undo takes it back). size and element_size are asked of the user; the rest has values of its own. Sizes from the standards (hexagon ISO 4014/4017 and ISO 4032, flange EN 1665 and EN 1661 up to M20, washers ISO 7089). Where: hole, a point [x, y, z] at the edge of a round hole (shell, solid or STEP part): the bolt goes in square to it, the grip is the plates found there and the length the next standard one, the head on the side the view looks from (head_side to choose: a direction pointing from the plates to the head); holes: several at once; or at and axis (the head's bearing face and the direction from head to nut); none: the origin, along z. grip: the plates' thickness between head and nut without the washers (give it where the plates are apart, e.g. with a tube between). It answers with the parts, the place, the hole found and the mesh quality. The material and the nodes are written in the deck's units, found from its own steel and aluminium cards (the answer's units; a note when they were not recognised, then ask the user and give units); size, element_size, length and grip are always mm, points and places the deck's length unit. It makes no hole, no contact and no preload: ask the user for the preload each time.

| Parameter | Type | |
|---|---|---|
| `size` (required) | `M5` · `M6` · `M8` · `M10` · `M12` · `M14` · `M16` · `M20` · `M24` |  |
| `element_size` (required) | number | mm |
| `length` | number | under the head, mm (default: the next standard length) |
| `grip` | number |  |
| `head` | `hex` · `flange` |  |
| `nut` | `hex` · `flange` · `none` |  |
| `washers` | `none` · `head` · `nut` · `both` |  |
| `class` | `8.8` · `10.9` · `12.9` |  |
| `units` | `auto` · `t-mm-s` · `kg-mm-ms` · `g-mm-ms` · `kg-mm-s` · `kg-m-s` · `g-cm-us` · `lbf-in-s` |  |
| `hole` | array of number |  |
| `holes` | array of array of number |  |
| `head_side` | array of number |  |
| `at` | array of number |  |
| `axis` | array of number |  |

### `penetration_check`

Skills → Penetration Check: on this device, between the shown parts (with parts selected: a pair needs a selected one) — surfaces that cut through each other (kind cut; depth: how far the piercing element's corners reach past the other's face) and nodes closer to another part than the half shell thicknesses (kind thickness, as LS-DYNA's initial penetration; solids 0). between_files (default when the deck has include files): only pairs from different include files (a dummy and a seat, not the parts inside one dummy); thickness (default true). Then the parts that penetrate are red, the other shown parts glass, and a white dot sits on each node where it penetrates (the crossing elements' nodes, the nodes too close), seen through the parts (penetration_restore puts the colours back and takes the dots away). Returns the pairs, deepest first (at most `limit`, default 100). With results open (2 states or more) it checks the deformed shape: states all (default) goes through every state and gives each pair its deepest state and time (deepest_time) and the first time it penetrates (first_time); the white dots follow the shown state; states now checks the shown state only. thickness is off by default on result states (parts in contact sit about a thickness apart).

| Parameter | Type | |
|---|---|---|
| `between_files` | boolean |  |
| `thickness` | boolean |  |
| `states` | `all` · `now` |  |
| `limit` | integer |  |

### `penetration_look`

Show one pair from the last penetration check alone (n: its place in the list, 0 = deepest): only its two parts shown, only its nodes as white dots, the camera turned to the point. n left out: every part and dot of the check again (as tapping the same row again).

| Parameter | Type | |
|---|---|---|
| `n` | integer |  |

### `penetration_restore`

Put back the colours (and the shown parts) from before the penetration check, take the white dots away and clear the check's list (the round arrow at the top right of the 3D view).

_No parameters._

### `section`

The section view: a plane square to the x, y or z axis cuts the model (the Section button: a tap shows X / Y / Z over it, a tap on one cuts; a tap on the button then takes the section away). axis 'o' takes it away. at: the plane's coordinate (model units, mm; default the whole model's middle). side: '+' the +axis half solid, '-' the −axis half, '0' only the section's lines; the other half is glass and not picked (+axis) instead of the lower. cut_away: the other half as glass (default) or hidden altogether (the button at the slider's left end). On a keyboard = and - move the plane by 1 mm. With results open, the solids cut are filled in the colours of their elements' values (a results file that holds the solids' inside, or a d3plot); solids_cut lists the parts with the largest values on the plane. Shells are cut as thick as their *SECTION_SHELL (T1 to T4, NLOC), as lines while that is too thin on the screen. Without parameters: what it is now, with the slider's range

| Parameter | Type | |
|---|---|---|
| `axis` | `o` · `x` · `y` · `z` |  |
| `at` | number |  |
| `side` | `+` · `-` · `0` |  |
| `cut_away` | `glass` · `hidden` |  |

### `movie`

Make a movie (MP4, 1920×1080, the Movie button beside Capture): with results of two states or more open, every state as the view shows it (about 5 s, or seconds); otherwise (or kind light) the view stays and the light sweeps from the screen's upper right to its upper left, the highlights moving over the model (4 s, or seconds); kind turn: one turn round the model about the vertical axis. Saved to path.

| Parameter | Type | |
|---|---|---|
| `path` (required) | string | A file name; the file comes back in the answer |
| `kind` | `auto` · `results` · `light` · `turn` |  |
| `seconds` | number |  |

### `look`

The look of the view (View menu): render realistic (reflections, default) or basic (flat lighting); mode solid or translucent (see inside); projection perspective or orthographic; background white, grey (default), black or #rrggbb. Give only what changes; the current look comes back.

| Parameter | Type | |
|---|---|---|
| `render` | `realistic` · `basic` |  |
| `mode` | `solid` · `translucent` |  |
| `projection` | `perspective` · `orthographic` |  |
| `background` | string |  |

### `view`

Fit (the shown parts fill the view, same direction) or a fixed view: bird (bird's eye), left (from -y), right (from +y), top (from +z), bottom (from -z). Fixed views keep the distance and zoom; add fit: true to fill the view too.

| Parameter | Type | |
|---|---|---|
| `name` (required) | `fit` · `bird` · `left` · `right` · `top` · `bottom` |  |
| `fit` | boolean |  |

### `camera`

Move the camera as a finger or the mouse would, about the point looked at: turn (degrees: right = the model turns right, up = the model tips back), roll (degrees, about the line of sight), zoom (× bigger on screen; 0.5 = half), pan (fractions of the view's height: right, up), target (look at this point [x,y,z], same direction). Or set: {pos, target, up} as the state command gives. Applied in that order; the camera comes back.

| Parameter | Type | |
|---|---|---|
| `turn` | object |  |
| `roll` | number |  |
| `zoom` | number |  |
| `pan` | object |  |
| `target` | array of number |  |
| `set` | object |  |

### `turn_center`

What the model turns about when dragged, as Option (Alt on Windows) + tap in the view: point [x,y,z] (the nearest node of the shown parts), or x, y as fractions of the view (the nearest visible node there; empty space: as reset), or reset (the centre of Settings → Turn about again). The node is followed through the results' states. Without arguments: what it is now.

| Parameter | Type | |
|---|---|---|
| `point` | array of number |  |
| `x` | number |  |
| `y` | number |  |
| `reset` | boolean |  |

### `part_at`

Which part is at a point of the view: x, y as fractions of the view (0,0 top left; 0.5,0.5 the centre). For a k part also the node nearest the point and the element there, in the deck's numbers (include offsets in), and the point.

| Parameter | Type | |
|---|---|---|
| `x` (required) | number |  |
| `y` (required) | number |  |

### `part_ids`

The deck's numbers of k parts (include offsets in): each part's nodes (all the nodes its elements use, inside a solid too) and elements (shells, solids, beams) as count, lowest, highest and the ranges of numbers that follow on (from–to; a part's numbers often come in a few ranges with gaps: give the ranges, not just lowest–highest). The *PART card window shows the same under its place. parts: default the selected parts. list: true also gives every number (a big part: a long answer). max_ranges: ranges given per part (default 200; range_count says how many there are). The first call on a deck reads it once (the Camry about 10 s).

| Parameter | Type | |
|---|---|---|
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `list` | boolean |  |
| `max_ranges` | integer |  |

### `find_ids`

Find by the deck's numbers (include offsets in): node (node numbers: the parts holding each, and where it is), element (element numbers: its part and kind, and where it is), pid (part IDs). The parts found are selected (select: false leaves the selection) and, with look (default true), the view turns to the first found and a yellow ball marks each found node or element on the user's page; Edit → Undo (undo) brings back the selection before. Numbers not in the deck are listed in not_found. A node inside a solid has a part but no ball (only the outside is drawn).

| Parameter | Type | |
|---|---|---|
| `node` | array of integer |  |
| `element` | array of integer |  |
| `pid` | array of integer |  |
| `select` | boolean |  |
| `look` | boolean |  |

### `capture`

Capture the view as the Capture button: a PNG at 2× the view's resolution with a transparent background (the model only), written to path.

| Parameter | Type | |
|---|---|---|
| `path` (required) | string | A file name; the file comes back in the answer |

### `state`

What is open and how it looks (perf: frame times while the view moved, page stalls in the last 2 minutes, JS heap where the browser tells it): model name, sources, parts / shown / selected counts, unsaved changes, the look, the lines, the camera, the settings, the status line; spot_welds: the spot weld beam parts drawn as cylinders (parts, beams, diameters from *SECTION_BEAM TS1).

_No parameters._

### `new_model`

File → New: close the model (unsaved changes are dropped).

_No parameters._

### `particles`

The particles in the open results: the gas of *AIRBAG_PARTICLE or *PARTICLE_BLAST (one cloud for each gas: in a blast 1 is the explosive's products and 2 the air, drawn see-through as a haze), SPH and discrete spheres (*ELEMENT_DISCRETE_SPHERE; these are parts of the model too). Without parameters: the clouds with what is drawn of them. cloud: its number (or all of them without it); show: draw it; color: solid, auto (as its part, or as the contour when it has that field), or a field's key (v velocity, p pressure, vm, ep, ro); left: also draw the gas that has left the bag or the air domain. Large clouds are thinned in the file (n of total).

| Parameter | Type | |
|---|---|---|
| `cloud` | integer |  |
| `show` | boolean |  |
| `color` | string |  |
| `left` | boolean |  |

### `result_values`

The post window's Element / Node button (Element for element fields such as stress and strain, Node for node fields such as displacement): on: true turns it on (later taps on the model tag values), on: false turns it off and takes all the value tags away. points: [[x, y, z], …] model points: a value tag at the nearest element (its face nearest the point) or node of a shown part with results, as a tap would. Returns the tags: kind, part, the deck's element or node number (k decks), the point now, and the shown field's value at the shown state (an element's value is the mean of its nodes' values in the results file). Element tags show with element fields and node tags with node fields; the other kind's tags are kept (kept_other_kind) and show again when such a field is picked.

| Parameter | Type | |
|---|---|---|
| `on` | boolean |  |
| `points` | array of array of number |  |

### `open_results`

File → Open Results: a .zmh results file (or an older view3d.bin, the 3D view file of a run) or a d3plot family (d3plot, d3plot01 …, all given; converted to a .zmh in the page itself, on the machine that has it open: nothing goes to a server) drawn on the open model, part by part by PID: the deformed shape over time and a contour.

| Parameter | Type | |
|---|---|---|
| `paths` (required) | array of string | Files: `"myfiles:<name>"` (My Files) or `"upload:<id>"` (from `upload_file` or `upload_url`) |

### `results`

The results shown on the model (after open_results): pick the state (frame, 0 = first, -1 = last, or time: the nearest state), the contour (field: a key from fields, or parts for the parts' own colours), play the animation or stop it, close them. On a keyboard the arrow keys do it: right / left one state on / back, down the first state, up the last. For an implicit run the page shows "i = <step>" instead of the time (implicit_step). Returns what is shown.

| Parameter | Type | |
|---|---|---|
| `frame` | integer |  |
| `time` | number |  |
| `field` | string |  |
| `play` | boolean |  |
| `loop` | boolean | with play: start again after the last state (0.5 s hold) until stopped (play: false, or the Play button) |
| `close` | boolean |  |
| `max` | number,null | the top of the colour scale of the shown field (above 0; null: the field's own maximum). 0 and below show in silver |
| `levels` | integer | the contour in that many equal colour levels with clean borders, 8 to 256; 0: the gradient (default) |
| `ref` | any | the reference point (as in a 3D results view): [x, y, z] (the result node nearest that model point as shown), "pick" (the next tap on the model sets it), or null (off). The model is drawn with its displacement taken off; the displacement field u becomes \|u − u_ref\| |

### `open_files`

File → Open (or Add to Model with add: true): S-Mesh's own file (.smh, or the older .cae3d), STEP (.step .stp) or LS-DYNA k (.k .key .dyn .inc, give a deck with its include files together). Open replaces the model without asking about unsaved changes.

| Parameter | Type | |
|---|---|---|
| `paths` (required) | array of string | Files: `"myfiles:<name>"` (My Files) or `"upload:<id>"` (from `upload_file` or `upload_url`) |
| `add` | boolean |  |
| `as_include` | boolean | File → Add to Model as Include: the k deck (with its includes) becomes an include of the open k deck, as Settings → Assembly says (settings assembly_include) |
| `wait` | boolean | false: answer at once and open in the background (big decks to a tablet take longer than a call may wait); state's opening and the status line show how far it is, the model name when done |

### `save`

File → Save (format smh, the default: S-Mesh's own file, name it .smh; cae3d is the same file under its older name; with the colours, glass, steel and lines of the parts, the tags and assemblies, the view (hidden parts, presets, section, camera, look, the results' reference points), and the k and STEP files as they are; the open model takes the file's name, as Save As) or Export as LS-DYNA k (format k), written to path. A deck with include files is written as a zip of one folder (the deck and every include file, include paths cut to bare names): give a .zip path.

| Parameter | Type | |
|---|---|---|
| `path` (required) | string | A file name; the file comes back in the answer |
| `format` | `smh` · `cae3d` · `k` |  |

### `my_files`

File → My Cloud: the account's S-Mesh files (.smh, .cae3d) on the server (the same on every device): name, size, when and on which device saved, where it is open. Needs a signed-in page.

_No parameters._

### `open_my_file`

Open a file from My Cloud (to have the same model on another device). Like any model opened on a signed-in page, this page takes it over; its settings come from the account.

| Parameter | Type | |
|---|---|---|
| `name` (required) | string |  |

### `reopen`

Reopen (the icon in the middle of a locked page): go on with the model here when it was opened on another device: this page holds it again, as it is on this page (what was changed there comes with a .smh saved there), and the other page is locked.

_No parameters._

### `earlier_view`

Until 2026-12-22 S-Mesh kept the view of a model (colours, hidden parts, tags, assemblies, presets, camera) in the account; now it is in the .smh only. When a model is opened that has such an earlier view, a bar offers it: this puts it on (Edit → Undo takes it back; save the model as .smh to keep it). ask: true only tells whether there is one.

| Parameter | Type | |
|---|---|---|
| `ask` | boolean |  |

### `offer_in_new_tab`

Offer a model for a tab of its own on this device, e.g. a part analysis cut out of the full model open here: the page shows a bar with "Open in New Tab"; when the user taps it, a new S-Mesh tab opens with the model (and its results, if given), and the model open here stays untouched. Use it where you cannot open a tab yourself (a tablet or phone); browsers open a tab only on the user's own tap, so ask the user to tap it. The new tab then shows in live_pages. The files wait in the user's browser (24 hours). Without paths: takes the offer away.

| Parameter | Type | |
|---|---|---|
| `paths` | array of string | Files: `"myfiles:<name>"` (My Files) or `"upload:<id>"` (from `upload_file` or `upload_url`) |
| `results` | array of string | Files: `"myfiles:<name>"` (My Files) or `"upload:<id>"` (from `upload_file` or `upload_url`) |
| `name` | string | shown in the bar; default the first file's name |

### `session`

The editing session of the open model: its fingerprint, whether this page holds it (else locked: black and white, only reopen works) and on which device it is open.

_No parameters._

### `save_my_file`

File → Save to My Cloud: the open model as a .smh on the server (name: default the model's; a different file with that name stays and this one gets "name 2"). Its view, tags and assemblies are in the file.

| Parameter | Type | |
|---|---|---|
| `name` | string |  |

### `delete_my_file`

Delete a file from My Cloud (cannot be undone: ask the user first).

| Parameter | Type | |
|---|---|---|
| `name` (required) | string |  |

### `show_box`

Draw the box(es) of a *DEFINE_BOX card (index from control_cards; _LOCAL, _ADAPTIVE, _COARSEN, _SPH, _TITLE too) translucent orange on the model, as a tap on its row in the CONTROL list (switches the list to CONTROL); the include's transforms applied. No index: none drawn. Edit → Undo (undo) shows the card before.

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |

### `control_cards`

The control cards of the k deck (the part list's CONTROL list, button K): every keyword block but *NODE, *ELEMENT_, *PART, *CONTACT_, *SET_, *MAT_, *SECTION_ and *INCLUDE, as index, keyword, file, line (1-based) and its first data line. keyword: only those whose keyword contains it (e.g. CONTROL_, DATABASE, CURVE).

| Parameter | Type | |
|---|---|---|
| `keyword` | string |  |
| `limit` | integer |  |

### `control_card`

Open a control card (by its index from control_cards) in the card window, as a 0.5 s press on its row does; returns its keyword, '$' lines and fields (named by the '$#' line above a card, else F1 …).

| Parameter | Type | |
|---|---|---|
| `index` (required) | integer |  |

### `set_control_card`

Change values of a control card (index from control_cards), written into the model's k file. values: by field name (the first field of that name); or changes: [{ line, field, value }] with line the index in control_card's lines (0 = the keyword line) and field the column (0-based).

| Parameter | Type | |
|---|---|---|
| `index` (required) | integer |  |
| `values` | object |  |
| `changes` | array of object |  |

### `contacts`

The contacts of the k deck (the part list's C mode): index, CID, title, keyword, kind (self: a single-surface contact, drawn yellow; surf: surface to surface, each side red on its normal's + side and blue on its − side; nodes: nodes to a surface, the nodes white balls), each side (parts, segments or nodes, how many) and which one is shown (null: all).

_No parameters._

### `show_contact`

Show contacts on the model (switches the part list to C): index (its place in contacts) or cid shows only that one and turns the camera onto it, fitted with some room; neither: all of them. The parts in no shown contact are Glass.

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |
| `cid` | integer |  |

### `contact_card`

The card of a contact (*CONTACT_…) as in its k file (a 0.5 s press on its row in the C list): keyword, '$' lines, fields named by the '$#' line or the manual's order (CID HEADING, card 1 SSID MSID SSTYP MSTYP …, card 2 FS FD DC VC VDC PENCHK BT DT, card 3 SFS SFM …, optional cards A to F: SOFT SBOPT DEPTH …); also opens the card window. index (its place in contacts) or cid.

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |
| `cid` | integer |  |

### `set_contact_card`

Change values of a contact's card by field name (e.g. fs, fd, vdc, sfs, sfm, soft, sbopt, depth, ignore; cid, heading): written into the model's k file, the contacts are read again. index or cid picks the contact.

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |
| `cid` | integer |  |
| `values` (required) | object |  |

### `loads_bcs`

The loads and boundary conditions of the k deck (the part list's LOADS & BCs list, button B): every *BOUNDARY_, *LOAD_, *INITIAL_ and *RIGIDWALL_ block as index, keyword, family, file, line, data entries, its first data line and what it acts on (nodes, segments, parts or the whole model, sets resolved). family: only BOUNDARY, LOAD, INITIAL or RIGIDWALL; keyword: only those whose keyword contains it.

| Parameter | Type | |
|---|---|---|
| `family` | string |  |
| `keyword` | string |  |
| `limit` | integer |  |

### `show_bc`

Show where a load or boundary condition acts (switches the part list to LOADS & BCs): index from loads_bcs. Its nodes are drawn as orange balls, its segments as yellow faces, its parts yellow (a *RIGIDWALL_PLANAR: also its plane as a translucent wall with the normal from the tail, the _FINITE rectangle or a square 1.5 times the model's size; with _FORCES its SSID segment set as faces and its nodes N1–N4 as blue balls); the other parts are Glass; the camera turns onto it. No index: none shown. Edit → Undo (undo) shows the one before.

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |

### `bc_card`

The card of a load or boundary condition (index from loads_bcs) as in its k file, as a 0.5 s press on its row: keyword, '$' lines and fields; also opens the card window. Change it with set_control_card-style values through set_bc_card.

| Parameter | Type | |
|---|---|---|
| `index` (required) | integer |  |

### `set_bc_card`

Change values of a load or boundary condition's card (index from loads_bcs), written into the model's k file (the list is read again). values: by field name (the first field of that name); or changes: [{ line, field, value }] with line the index in bc_card's lines (0 = the keyword line) and field the column (0-based).

| Parameter | Type | |
|---|---|---|
| `index` (required) | integer |  |
| `values` | object |  |
| `changes` | array of object |  |

### `assemblies`

The open model's assemblies (Edit → Create Assembly; the part list's ASSEMBLY view, button A): number, name, how many parts, their PIDs and names, how many are hidden, whether all are selected. Once there is one, RESTS (number 0, auto: true) is there too: the parts in no other assembly, kept by S-Mesh as the others change (gone when it is empty; not renamed or deleted).

_No parameters._

### `create_assembly`

Make one assembly of parts (Edit → Create Assembly makes it of the selected parts, 1 or more). Without parts: the selected parts. The part list turns to ASSEMBLY. Undone by undo.

| Parameter | Type | |
|---|---|---|
| `parts` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `name` | string | its name (default "Assembly <n>") |

### `assembly_card`

Open an assembly's card (a 0.5 s press on its row in the ASSEMBLY list): its comment lines as written at the end of the main k file, above *END, with its name to change (rename_assembly). Returns the lines.

| Parameter | Type | |
|---|---|---|
| `assembly` (required) | integer or string | the assembly: its number or its name |

### `rename_assembly`

Rename an assembly (a 0.5 s press on its row in the ASSEMBLY list). Undone by undo.

| Parameter | Type | |
|---|---|---|
| `assembly` (required) | integer or string | the assembly: its number or its name |
| `name` (required) | string |  |

### `edit_assembly`

Put parts into an assembly there is (add) or take parts out of it (remove), as Edit → Add to Assembly / Remove from Assembly do with the selected parts; the parts themselves, their colours and the other assemblies stay. A part may be in more than one assembly: move: true takes the added parts out of the others. Not for RESTS (it follows), and not down to no part (delete_assembly). Undone by undo.

| Parameter | Type | |
|---|---|---|
| `assembly` (required) | integer or string | the assembly: its number or its name |
| `add` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `remove` | array of integer or string | Parts: list indexes (from the parts command), exact names, name patterns with * (any case), "pid:<PID>", a PID range "pid:<from>-<to>" or the parts of include files "file:<file name pattern>" (e.g. "file:dummy_*.k"; the parts of the files it includes too). Names that match nothing are left out and listed as unmatched; nothing matching at all is an error. |
| `move` | boolean |  |

### `delete_assembly`

Delete an assembly (its × in the ASSEMBLY list); its parts stay in the model. Undone by undo.

| Parameter | Type | |
|---|---|---|
| `assembly` (required) | integer or string | the assembly: its number or its name |

### `show_assembly`

Act on an assembly's parts as its row does: select (a tap), add to the selection, unselect, hide / show (its eye), or show only them. Turns the part list to ASSEMBLY.

| Parameter | Type | |
|---|---|---|
| `assembly` (required) | integer or string | the assembly: its number or its name |
| `action` | `select` · `add` · `unselect` · `hide` · `show` · `show_only` |  |

### `sets`

The sets of the k deck (the part list's SET list, button T): every *SET_ block (PART, NODE, SEGMENT, SHELL, SOLID, BEAM, DISCRETE; _LIST, _ADD, _LIST_GENERATE and _GENERAL resolved) as index, type, sid, title, keyword, file, line, used (false: no other card of the deck names it, in italics in the list; true may still be unused when a small ID is met as another value), how many items, whether it can be drawn, and for part sets their PIDs. type: only that kind (part, node, …); sid: only that number.

| Parameter | Type | |
|---|---|---|
| `type` | string |  |
| `sid` | integer |  |
| `limit` | integer |  |

### `show_set`

Show a set on the model (switches the part list to SET): index (from sets) or type and sid. A part set's parts are drawn red (hidden ones shown for it); for a node, segment or element set the parts its nodes or faces lie on are red (shown even when hidden) with the nodes as orange balls and the segments / elements as yellow faces; the other shown parts are Glass; the camera turns onto it. Neither index nor sid: none shown, and the view before (hidden parts, camera) comes back. Edit → Undo (undo) shows the one before.

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |
| `type` | string |  |
| `sid` | integer |  |

### `set_card`

The card of a set (*SET_…) as in its k file, as a 0.5 s press on its row in the SET list: keyword, '$' lines and fields (named by the '$#' line or the manual: SID DA1 … SOLVER, then NID1 … / PID1 … / EID1 … / N1 N2 N3 N4 … / OPTION E1 …); also opens the card window (up to 300 data lines). index or type and sid.

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |
| `type` | string |  |
| `sid` | integer |  |

### `set_set_card`

Change values of a set's card, written into the model's k file (the sets are read again). values: by field name (the first field of that name, e.g. sid, da1, solver, title); or changes: [{ line, field, value }] with line the index in set_card's lines (0 = the keyword line) and field the column (0-based). index or type and sid picks the set.

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |
| `type` | string |  |
| `sid` | integer |  |
| `values` | object |  |
| `changes` | array of object |  |

### `misc_cards`

The MISC list of the part list (menu MISCELLANY, button X): every keyword block no other list shows (the special elements *ELEMENT_MASS / _DISCRETE / _INERTIA / _SEATBELT_…, *MAT_ADD_ / *MAT_THERMAL_, other *PART_, *NODE_, *SET_, *CONTACT_ and *ELEMENT_ keywords, *KEYWORD, *COMMENT …) as index, keyword, file, line (1-based) and its first data line. keyword: only those whose keyword contains it.

| Parameter | Type | |
|---|---|---|
| `keyword` | string |  |
| `limit` | integer |  |

### `misc_elements`

The special elements of the k deck (the MISC list's element rows): index, letter (M mass, D discrete, S seat belt accelerometer / retractor / slip ring / sensor / pretensioner, I inertia), keyword, id, nodes, PID, file, line, where its letter goes (at; null: no node of its own, not shown), selected or not. letter or keyword: only those.

| Parameter | Type | |
|---|---|---|
| `letter` | `M` · `D` · `S` · `I` |  |
| `keyword` | string |  |
| `limit` | integer |  |

### `show_misc`

Select special elements, as a tap on their rows in the MISC list or on their letters on the model (switches the part list to it; while it is shown every special element shows on the model as its letter M, D, S or I, once some are selected only those, ringed white, their rows selected): elements (indexes from misc_elements), letter (all of that letter) or keyword (all of that keyword); groups: keywords of special element groups selected as a tap on their group row (only their letters show, with the elements selected; nothing selected: all); on false unselects them; clear unselects all elements and groups first. The view turns to the last element selected.

| Parameter | Type | |
|---|---|---|
| `elements` | array of integer |  |
| `letter` | `M` · `D` · `S` · `I` |  |
| `keyword` | string |  |
| `groups` | array of string |  |
| `on` | boolean |  |
| `clear` | boolean |  |

### `misc_card`

Open a card of the MISC list in the card window (index from misc_cards; or element: an index from misc_elements opens its block), as a 0.5 s press on its row; returns its keyword, '$' lines and fields (named by the '$#' line or the manual).

| Parameter | Type | |
|---|---|---|
| `index` | integer |  |
| `element` | integer |  |

### `set_misc_card`

Change values of a MISC list card (index from misc_cards), written into the model's k file. values: by field name (the first field of that name); or changes: [{ line, field, value }] with line the index in misc_card's lines (0 = the keyword line) and field the column (0-based).

| Parameter | Type | |
|---|---|---|
| `index` (required) | integer |  |
| `values` | object |  |
| `changes` | array of object |  |

### `select_color`

Select the parts of one colour, hidden ones too (the button beside Select All / Unselect All: a ball for each colour the parts have now). Without color: the colours in use (hex, steel, glass, how many parts, how many hidden), the most used first. color: #rrggbb (as drawn; add steel or glass when it is one), or the number of the colour in that list (1 = the most used). mode set (default) or add.

| Parameter | Type | |
|---|---|---|
| `color` | string or integer |  |
| `steel` | boolean |  |
| `glass` | boolean |  |
| `mode` | `set` · `add` |  |

### `part_card`

The *PART card of a part as in its k file (a 0.5 s press on its row): keyword, '$' comment lines, the fields and their values; it also opens the card window.

| Parameter | Type | |
|---|---|---|
| `part` (required) | integer or string |  |

### `set_part_card`

Change values of a part's *PART card (TITLE, SECID, MID, EOSID, HGID, GRAV, ADPOPT, TMID, and the *PART_CONTACT / *PART_INERTIA fields): written into the model's k file. PID cannot be changed.

| Parameter | Type | |
|---|---|---|
| `part` (required) | integer or string |  |
| `values` (required) | object |  |

### `part_ref_card`

Open a part's *PART card and, above it, the *SECTION or *MAT card its SECID / MID points to (a tap on that field in the card window). Returns that card's keyword and fields; change it with set_ref_card.

| Parameter | Type | |
|---|---|---|
| `part` (required) | integer or string |  |
| `kind` (required) | `MAT` · `SECTION` |  |

### `list_mode`

What the part list lists (the pull-down left of Select All): part (default), mat (materials: their parts' MID), section (SECID; with thickness), contact, control, set, bc (loads and boundary conditions) or misc.

| Parameter | Type | |
|---|---|---|
| `mode` (required) | `part` · `asm` · `mat` · `section` · `contact` · `control` · `set` · `bc` · `misc` |  |

### `refs`

The materials (MAT) or sections (SECTION) of the model: ID, keyword, title, thickness (sections), the parts using it (indexes), used (false: no part uses it, in italics in the list), and whether they are all hidden / all selected.

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `MAT` · `SECTION` |  |

### `find_parts`

Find parts (PART: words in the name or PID; conditions on pid, secid, mid, shells, solids, lines, nodes), or materials (MAT) or sections (SECTION) by words (in ID, name, keyword) and card values (field=value, != < > <= >=, e.g. 't1<1', 'sigy>300', 'elform=16', 'thick<1.2'; all must hold) and the parts using them, as the find box above the M / S list. action: none (only list), select (only these parts), add, show_only, hide, show. list: also switch the part list to that kind with the query in its box (default true).

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `PART` · `MAT` · `SECTION` |  |
| `query` (required) | string |  |
| `action` | `none` · `select` · `add` · `show_only` · `hide` · `show` |  |
| `list` | boolean |  |

### `select_ref`

Select the parts of materials / sections (as a tap on their rows): mode set (only these), add, remove.

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `MAT` · `SECTION` |  |
| `ids` (required) | array of integer or string |  |
| `mode` | `set` · `add` · `remove` |  |

### `hide_ref`

Hide the parts of materials / sections (their eye in the list).

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `MAT` · `SECTION` |  |
| `ids` (required) | array of integer or string |  |

### `show_ref`

Show the parts of materials / sections again.

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `MAT` · `SECTION` |  |
| `ids` (required) | array of integer or string |  |

### `ref_card`

The card of a material (*MAT_…) or section (*SECTION_…) as in the k file (a 0.5 s press on its row): keyword, '$' lines, fields named by the '$#' line; also opens the card window.

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `MAT` · `SECTION` |  |
| `id` (required) | integer or string |  |

### `set_ref_card`

Change values of a material's or section's card by field name (as in its '$#' line, e.g. ro, e, sigy, t1): written into the model's k file. The ID cannot be changed.

| Parameter | Type | |
|---|---|---|
| `kind` (required) | `MAT` · `SECTION` |  |
| `id` (required) | integer or string |  |
| `values` (required) | object |  |

### `recent_files`

File → Open Recent: this browser's last 10 models opened, newest first: index, name, files, where (device, myfiles, mac with its path), when, parts, and how it opens again (handles: Chrome / Edge keep the files' places; myfiles; pick: the files must be chosen again on the device).

_No parameters._

### `open_recent`

Open recent model index (0 = the newest, as recent_files). My Cloud ones open from the server; ones with handles open where the browser still allows reading them (else the user opens it on the device: File → Open Recent); the others need the files chosen on the device (for files from the Mac, use open_files with the path).

| Parameter | Type | |
|---|---|---|
| `index` (required) | integer |  |

### `shortcuts`

File → Settings → Keyboard shortcuts: a key alone (no ⌘ / Ctrl / Alt / Shift) outside text fields does an action; the key's place counts (F also with the Korean input on). Defaults: F fit, L left view, R right view, B bottom view, P / A / M / S the part list as PART / ASSEMBLY / MAT / SECTION, N Skills → Measure, T Add Tag (Tag on as the selection mode; the selected nodes / elements / parts tagged at once), V keep the selection, W bring it back (its mode too). set: { key: action (its id, or the person's own words in any language, e.g. "위에서 보기") or null to remove }, e.g. { "T": "top" } (keys: a letter, a digit, F1 … F12, a punctuation key); reset: true for the defaults. Answers the keys and every action there is.

| Parameter | Type | |
|---|---|---|
| `set` | object |  |
| `reset` | boolean |  |

### `account_tier`

The signed-in account's tier: admin (every feature), beta (beta tester: also Edit → Mid Surface, Create Elements, Remesh), paid or free; and the features this page hides for it.

_No parameters._

### `reload_page`

Reload this S-Mesh page (after a new build is deployed): the open model, its view and the unsaved state come back from this browser as after any reload. Refused while a file is being opened or saved or a mesh is being made; answers first, then reloads.

_No parameters._

