(WIP. Not all tools included)
# Basic Tools
## Prefixes
A prefix is a symbol that can be used to quickly format a tag on the Tagger window. By default it comes with the prefix `@` and it'll convert it to `* (character)`, where the `*` is replaced by the input.
> Example: `@mario` would convert to `mario (character)`

You can add repeated symbols as prefixes such as @@ and it won't conflic with the single @ prefix.

> It is highly advised you don't use letters as prefixes as you might end up with unwanted tags.

You can also do more advanced formatting that includes multiple words. For example, adding ! as a prefix with the format `{0} with {1}` will allow us to call it from the tagger like this `!cookies,tea` and it'll add the tag `cookies with tea`.
You can also repeat them: `{0} with {1}. Oh, did I say {0}?` Calling it with `cookies,tea` will result in `cookies with tea. Oh, did I say cookies?`

You can now also call prefixes and add multiple tags by separating each tag with `|`.
> Adding the prefix `#` with the value `@{0}|plumber` when used like `#mario` would add 2 tags: 
> * `@mario` -> `mario (character)`
> * `plumber`

You can test the prefixes on the right if you want to see how it works. Just write it and press `enter` or press the `Test` button.



# Advanced Tools
## Batch create tags
This tool will allow you to create "template tags" in an easy manner.
> Template tags refers to tags that change very little between them. For example `red hat`, `blue hat` & `yellow hat`.

To create a batch of tags you first need to fill the `Tag` field. As an example we'll use the "hat" tag. So you write "hat" and add the wildcard `*` where you want the color name to be: `* hat` -> `blue hat`
You can also set a category and a priority for the tag, as well as write a wiki, tooltip, parents suggestions and aliases. All of these fields accept the wildcard `*` and will replace it with the variant.

You can also add more formats other than colours by adding them on the line below and pressing `enter`.

Once you've filled out everything you can press Generate and the tool will generate all the tag files and they'll be ready for immediate use. If you had an existing tag that the batch creator is trying to replace it'll give you the option to choose between replacing it or skipping it.

### Example
![batchCreateTags](https://github.com/Ketei/tagit-2/assets/137458469/18bc589b-5458-477b-87f0-6d6c36ddf07f)
In this example the next tags with the category `Color` and priority `1` will be created:
| Tag | Wiki | Tooltip | Parents | Aliases |
| --- | --- | --- | --- | --- |
| `black fur` | Fur that is black | Black fur | fur, black body | black furred |
| `blue fur` | Fur that is blue | Blue fur | fur, blue body | blue furred |
| `sticky fur` | Fur that is sticky | Sticky fur | fur, sticky body | sticky furred |
| `glowing fur` | Fur that is glowing | Glowing fur | fur, glowing body | glowing furred |