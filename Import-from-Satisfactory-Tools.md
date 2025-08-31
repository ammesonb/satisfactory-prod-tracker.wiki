# Satisfactory Tools Import

You can import factory recipes directly from Satisfactory Tools using their solver API responses.

## Step-by-Step Instructions

1. :factory: Create a factory on [Satisfactory Tools](https://www.satisfactorytools.com/1.0/production) as usual
2. :wrench: Open the browser dev tools (F12, Shift+Ctrl+I, Option+Command+I)
3. :globe_with_meridians: Go to the Network tab → Reload page → Find "solver" requests
4. :mag: Use the requests pane to find the desired factory

![Dev Tools](https://raw.githubusercontent.com/ammesonb/satisfactory-prod-tracker/main/images/satisfactory-tools-import.png)

5. :clipboard: In the solver request, go to the "Response" tab
6. :page_facing_up: Copy all lines starting with "Recipe\_"

![Response Recipes](https://raw.githubusercontent.com/ammesonb/satisfactory-prod-tracker/main/images/satisfactory-tools-response.png)

7. :inbox_tray: Paste into the Recipes field below (one per line)

## Tips
- Each recipe should be on its own line
- Ensure each recipe fits onto one whole line, should look like `"Recipe_*@100#Building": "qty"`
- Only copy lines that start with "Recipe_"
- The import will automatically parse the recipe names, buildings, and quantities