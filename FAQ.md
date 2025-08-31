# Frequently Asked Questions

## Usage & Features

### Q: Can this tool build my production chains for me?
A: No, it cannot. There are several very good production "solvers" already in existence which do this quite well, and handle many optimizations. I'd recommend [Satisfactory Tools](https://www.satisfactorytools.com/1.0/production), as that is what this was designed to work with.

### Q: What's the difference between this and other Satisfactory tools?
A: Most other tools focus on the production "solving" aspect. This tool specifically tracks **connections between factories** - showing you exactly where each input comes from and where outputs go across multiple floors. It also provides persistent memory of your build state, which most of the solvers currently do not. 

### Q: Can I sync factories to the cloud?
A: Not currently, as that requires hosting somewhere. I've seen some tools use Google accounts/drive, so support may be added for that in the future.

### Q: Can I use this offline?
A: Yes, once loaded, the tool works entirely in your browser without requiring an internet connection.

### Q: Does the tool support modded recipes?
A: Not yet, as it bases all recipes off the JSON data from Satisfactory Tools. If you have an idea about how to incorporate mod recipes in a similar format, please open a [feature request issue](https://github.com/ammesonb/satisfactory-prod-tracker/issues/new/choose) with the details!

### Q: Why do I see surplus products not shown in Satisfactory Tools?
A: This happens because the tool uses a simpler recipe-linking approach than full matrix solvers. It evaluates recipes in batches rather than re-optimizing when later recipes produce earlier ingredients. These surpluses are usually small amounts (like excess water) that can be easily incorporated when building.

### Q: What gets saved when I share a factory?
A: Everything - your factory layout, recipe assignments, floor configurations, and even build progress if you've marked items as completed.

### Q: Can I import recipes from other Satisfactory utilities besides Satisfactory Tools?
A: Currently only Satisfactory Tools import is supported, but you can always enter recipes manually. If you have a suggestion how to implement this for other solvers, please open a [feature request issue](https://github.com/ammesonb/satisfactory-prod-tracker/issues/new/choose)! 

## Technical Issues

### Q: My factory isn't validating. What's wrong?
A: Check that all your recipe counts are correct, and that each has enough input materials. Fractional counts are supported, e.g. `Pure Iron Ingot x1.5`. (Raw resources like iron ore, water, etc. don't need sources)

### Q: The Satisfactory Tools import isn't working. What should I check?
A: Make sure you're copying lines that start with "Recipe_" including the quotes, and that each recipe is on its own line. Check the [instructions](../Import-from-Satisfactory-Tools) for more info.

### Q: Is there a limit to how many recipes or floors I can have?
A: No hard limits, though very large factories may impact browser performance.