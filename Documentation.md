# Documentation

`to_excel(image: Image, path: str, lower_image_size_by: int = 10, **spreadsheet_kwargs) -> None`:
This function generates a `.xlsx` file for your image by coloring the spreadsheet's cells the same color of each corresponding pixel.
* ## `to_excel` Parameters

    * `image`: Your image opened using the `PIL.Image` module;
    * `path`: The path that you want to save your output file. Example: `/home/user/Documents/my_image.xlsx`;
    * `lower_image_size_by`: A factor that the function will divide
    your image's dimensions by. Defaults to `10`;
       * It is very important that you lower your image's dimensions because a big image might take the function a long time to process plus your spreadsheet will probably take a long time to load on any software that you use to open it;
    * `**spreadsheet_kwargs`: See below.
        * `row_height` (`float`): the rows' height. Defaults to `15`;
        * `column_width` (`float`): the columns' width. Defaults to `2.3`;
            * The default values on `row_height` and `column_width` were specifically thought out so that they make the cells squared, however - as any hardcoded value - they might not do the trick on your device. That is when you might want to tweak them a little bit.
        * `delete_cell_value` (`bool`): wheter to keep or not the text corresponding to that color. Defaults to `True`;
        * `zoom_scale` (`int`): how much to zoom in or out on the spreadsheet. Defaults to `20` which seems to be the default max zoom out on most spreadsheet softwares.
* ## `to_excel` Return
    * `return`: `None`, but outputs a `.xlsx` file on the given `path`.

***
`to_minecraft(image: Image, path: str, lower_image_size_by: int = 10, player_pos: Tuple[int] = (0, 0, 0)) -> None`: Saves an image as a minecraft datapack that when loaded into your world will build a pixel art of it on the player's position.

* ## `to_minecraft` Parameters
    * `image`: Your image opened using the `PIL.Image` module;
    * `path`: The path that you want to save your datapack. Example: `/home/user/Documents/my_image_datapack`;
    * `lower_image_size_by`: A factor that the function will divide
    your image's dimensions by. Defaults to `10`;
    * `player_pos`: The player's (x, y, z) position. Defaults to `(0, 0, 0)`.
* ## `to_minecraft` Return
    * `return`: `None`, but outputs a datapack on the given `path`.
