# Estimate a death from before installation

The Script API cannot read the vanilla Recovery Compass's hidden target or needle angle. The add-on therefore cannot automatically import a death that happened before installation. Its optional survey tool lets you manually align the vanilla needle from two or three positions and estimates the horizontal intersection.

This workflow is available only before the add-on has an exact latest-death record. Once the add-on observes a death, use its exact record and history instead.

## Before starting

- Obtain the same vanilla Recovery Compass that still points to the earlier death.
- Travel to the dimension where the needle points steadily. A spinning needle cannot be used.
- Use first-person view.
- Expect approximate X/Z only. Y cannot be recovered.
- Keep the target reasonably distant while taking bearings; small alignment errors become large location errors.

## Take the readings

1. Hold the Recovery Compass, stand, then crouch to open the main menu.
2. Choose **Estimate an earlier death**.
3. Read the instructions and choose **Needle is steady — begin reading**.
4. Close the form, stand still, turn until the compass needle points straight ahead, and let its animation settle.
5. Crouch once. The add-on saves your position, facing direction, and dimension as the first reading.
6. Move at least **50 blocks from every previous reading**, preferably **50–100 blocks sideways** relative to the target direction. Moving directly toward the target gives weak geometry.
7. Crouch to reopen the menu, choose **Take next compass reading**, align again, then crouch once to capture.
8. After two valid readings, the add-on saves an estimated X/Z. Take a third reading from another separated position to check agreement.

The completed estimate appears in chat and can supply coordinate guidance. Its Y is displayed as unknown. The dimension is based on your choice to take readings where the needle appeared steady; script cannot verify that choice.

## Automatic rejection checks

The tool rejects:

- fewer than two or more than three readings for an intersection;
- readings from different dimensions;
- any pair of positions less than 50 blocks apart;
- bearings that are too parallel;
- an intersection behind a captured facing direction;
- a third-reading fit whose lines disagree by more than 16 blocks;
- non-finite results or results outside ±30,000,000 blocks.

A rejected reading does not erase previous valid readings. Reopen the menu, move or align again, and retry.

## Clear or interrupt a survey

Choose **Clear compass survey and estimate** to erase pending readings and the saved estimate. Recorded exact deaths are retained. Partial readings are session-only and disappear on reconnect/restart.

If you die while a survey is active, the new exact death clears that survey and estimate. If an exact latest death already exists, the menu refuses to begin a survey because exact event coordinates are more reliable.

## Accuracy limitations

Two nonparallel lines mathematically intersect even when both manual alignments contain error. The vanilla compass animation has a finite set of sprite orientations, and judging “straight ahead” is subjective. The rejection checks identify weak or inconsistent geometry; they do not prove a numeric accuracy radius. Treat the result as a search area and use terrain memory, coordinates, and the vanilla needle together.
