Welcome to the CLAMS Wrangler wiki!

CLAMS Wrangler is designed to have a simple interface that is easy to use and lets you quickly process your raw data in seconds.

## Usage

```Directory Path``` - Click "Browse" and select the directory containing all of the exported .csv files you want to process. They must all be placed into one directory. You must export the data for each channel as a .csv, CLAMS Wrangler can not process the raw data formats (.ADTA, .BDTA, .CDTA, .MDTA, .PDTA). 

```Trim Hours``` - This is the number of hours you want to trim from the beginning of your data. For most CLAMS studies, it is recommended to trim at least 24 hours from the start of data collection to allow the animals to adjust to the new environment and for the sampling readouts to stabilize.

Trim hours has an additional option that allows you to define what light cycle to start in following the trim, which is either the light (LED LIGHTNESS = 100) or dark (LED LIGHTNESS = 100) cycle. Select "Start Light" or "Start Dark", respectively. If you do not select an option, it will just start and whatever the next light cycle is.

```Keep Hours``` - This is the number of hours you want to retain following the trimming. For most CLAMS studies, at least 72 hours is a good starting point.

```Bin Hours``` - This is the size of the data bins in hours. It must be a factor of 12 (1, 2, 3, 4, 6, 12). This option lets you quickly explore different bin sizes and potential impacts on data interpretation.

```Config File``` - Click "Browse" to select a config file. If there is an existing one, you can select that. If there is no existing config file, the program will create a *config* directory in the location of your .csv files with a .xlsx file that has an ```ID``` and ```GROUP LABEL``` column. Fill out the ID and corresponding group label (e.g. 'Control', 'Treatment') for each subject and save.

Alternatively, you can manually enter the ID and group label using the input boxes in the CLAMS Wrangler GUI.

---

After all setting are configured, simply click ```Start Processing``` to run the program. If there are errors they will output to the text box above the button.
