# Image Edit Verification

## Inventory the edit first

- Write a short inventory from the user's words and the original image before generating anything, split into what stays unchanged, what changes and what is removed.

- Treat the original image as the base unless the user asks for a different scene, and name the elements most likely to drift, such as cabinets, appliances, fixtures, walls and background objects.

- Carry the exact requested values into the generation prompt, such as a count, a side, a colour or a material, instead of a vague style description.

## Generate from the original

- Start each new attempt from the original image and the full inventory, not from a flawed generated version that already added or replaced elements.

- Restate the unchanged elements in the prompt as kept elements, because naming only the change invites the generator to import a new scene.

- Change one disputed element at a time when repeated attempts keep altering other parts of the image.

## Inspect the result element by element

- View the actual output image with `the file reader` before presenting it, and check every inventory item against what is visibly there.

- Mark each item as visibly satisfied, visibly wrong or not decidable from the output, and never upgrade a wrong or undecidable item to done in your wording.

- Regenerate or report the mismatch when a removed element is still present, a kept element was replaced, or an added element appears in the wrong place, count or finish.

- Stop after two failed attempts on the same element and say plainly which item the generator keeps getting wrong, rather than presenting the next attempt as fixed.

## Present only what inspection supports

- Present the image with a short line naming what you verified in the output and any item that still differs from the inventory.

- Lead with an unresolved mismatch instead of a success claim when part of the request is still open.

- Restate the final agreed specification in words beside the image, so the user can judge the picture against the same list you checked.

## Alternatives for better results

- Ask for a marked up copy or a circled region when the user means one specific part of a larger element, because a region removes ambiguity a written description leaves.

- Offer a side by side of the original and the edit when several elements changed, so differences the generator introduced are easy to spot.

- Fall back to written specifications and a cost range when generation keeps replacing the original scene, and say that the images are not a reliable preview.
