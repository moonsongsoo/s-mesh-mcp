# Examples

Things to ask Claude once the `s-mesh` MCP server is added and an S-Mesh page is open.

## Open a deck from your computer

> Upload `~/models/seat/seat.k` and its include files to S-Mesh and open them.

Claude reads the files, sends each with `upload_file`, then calls `open_files` with the `upload:<id>` paths (the deck and its
includes together).

## Parts by thickness

> In S-Mesh, list the sections thinner than 1 mm and show only the parts that use them.

`find_parts` with `kind: SECTION`, `query: "t1<1"`, `action: "show_only"`.

## Change a card

> Set the yield stress of MAT 2000001 to 355 MPa.

`ref_card` reads the card (field names from its `$#` line), `set_ref_card` writes the new value into the k file inside the model.
Save it afterwards (`save` returns the deck, or `save_my_file`).

## A picture

> Show the driver seat from the left with mesh lines and give me a picture.

`show_only`, `lines`, `view` (`left`, fit), then `capture` (a PNG comes back) or `screenshot`.
