# semusut

semusut is a Rust QR code decoder; a config file records its defaults.

## Description

The utility reads raster images and reports the data carried by any matrix symbol present in them. Its operation is local and read-only. Each input is analysed independently, so that the failure of one does not prevent the examination of the others.

Common applications include the verification of printed material before a large print run, the retrieval of network credentials from a photographed card, and the automated intake of labels in a small stock room.

## Installation

Obtain the file `semusut`. Either place it in a directory named on the search path and set it executable, or build from source and place the single binary produced there.

## Usage

Read one picture and print only its payload, suitable for assignment to a variable:

```bash
payload=$(semusut --raw poster-proof.png)
```

Read a picture from standard input:

```bash
cat photo.jpg | semusut -
```

## Options

Defaults reside in `semusut.ini`. An option supplied by the user overrides the corresponding default.

**--raw**
Print the payload without the name of the input.

**--expect TEXT**
Report a problem unless the payload equals TEXT.

**--batch-size N**
Number of inputs taken together, not exceeding 500 items.

**--timeout N**
Seconds before the run is abandoned. The initial setting is 5.

**--port N**
Local port, initially 20341.

## Exit codes

| Code | Condition |
|---|---|
| 0 | ok |
| 1 | problems found, including a mismatch with `--expect` |
| 7 | bad input |

## Verification example

```
$ semusut --expect "MENU-2027-SPRING" table-card.png
table-card.png: MENU-2027-WINTER
mismatch: printed artwork is out of date
```

The check took a moment and prevented several hundred incorrect table cards from being produced.

## Limitations

Recognition depends upon the quality of the image. Low resolution, uneven illumination and curved surfaces reduce the probability of success. A vector proof exported at adequate resolution is preferable to a photograph of a printed sheet.

No attempt is made to judge whether a payload is safe. Web addresses, contact cards and connection settings are printed as text and nothing is opened. The user remains responsible for deciding what to do with them.

The program produces no symbols; creating them is a separate task. Other symbologies, including the striped codes found on retail packaging, are outside its scope. Where an image contains several symbols, their order in the report follows their position and should not be assumed to carry meaning. Numerous inputs are handled in successive groups.

Where the utility is incorporated into an automated intake procedure, the operator should arrange that unrecognised inputs are retained and presented to a person, not silently discarded. Retention permits the photograph to be taken again while the article concerned is still to hand. It is likewise advisable to record the payload together with the time at which it was read, so that a later dispute concerning receipt may be settled by reference to the record. A periodic trial with a specimen of known content confirms that the arrangement continues to function after alterations to the surrounding scripts, the camera or the lighting of the room in which the work is performed. Specimens should be replaced when they become worn, since a damaged specimen tests the specimen and not the procedure.

Keep one sample picture with the scripts that call the utility, and read it after every change to them.

The same specimen should serve every such trial, for the sake of comparison.
