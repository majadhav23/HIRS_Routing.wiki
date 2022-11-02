Welcome to the HIRS_Routing wiki!

***Every Thursday morning TSD will send an email notifying the flat file containing all current Zip Code routings is available and ready to use.*** 

Steps:
1.Grab the Routing.zip from TSD email
> Select “Save”
> Paste the following path into the “File Name” field  \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files\
> Click “Save”
> Overwrite existing Routing.zip file
> Click “Open Folder” 
> Right Click on ‘routing.zip’
> Select “Extract All”
> Click “Next” 
> Copy and Paste the following Path in the Extraction Wizard: \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files\Routing
> Click “Next”
> Leave “Show Extracted Files” checked
> Click “Finish”

2.Change name of file to today’s date to the end of the “Routing.txt” file  
> Open the Routing.txt file (in Routing.zip folder – see below) and add today’s date to the end of the file name. (Ex. Routing mm-dd-yyyy.txt)
> \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files\ 

3.Remove heading and footer info from text file. 
> Open the Routing [Today].txt file in notepad 
> Remove the first 4 lines (heading info) and last few with blank and recap info.
> Save the file
> Close notepad

4.Archive last weeks ‘ZipRouting’ Table. 
> Launch the ZipRoutings.mdb
> Rename the ZipRouting table with today’s date (Ex. ZipRouting mm-dd-yyyy)
> Export the ZipRouting (Today’s Date) table to the ZipRoutingArchive.mdb 
> Right Click on ZipRouting (Today’s Date)
> Select “Export” -> “Access ”
> Copy the below path and paste in to the “File Name” field \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings
> Click “Browse”
> Select “ZipRoutingArchive.mdb”
> Click “Save”
> Click “OK” 
> Leave file name as is.
> Leave “Definition and Data” checked. 
> Click “OK”
> Click “Close”

5.Delete the last weeks ZipRouting table (now w/ today’s date appended to it).
	***In the ZipRoutings database not the ZipRoutingsArchive***
> Right click on ZipRouting table (w/ today’s date)
> Select “Delete” 
> Click “Yes” 

6.Import the new zip routings text file to ZipRoutings.mdb.
> Right Click on the ZipRoutings_Backup Table in the Table Viewer
> Select “Import” >> “Text File”
> Copy and Paste the below path into the “File Name” field \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files\Routing\ 
> Click “Browse”
> Select “Routings(Today’s Date).txt
> Click “OK” 
> Make sure “Fixed Width – Fields are aligned…” is selected, 
> Click “Advanced”
> Click “Specs”
> Select “Zip Routing Import Specification (new)” 
> Click “Open”
> Click “Ok”
> Click “Next”(X4) 
> Name the table ZipRouting
> Click “Finish”
> Click “Close” 

7.Reformat the ZipRouting Table
> Open the new ZipRouting table in Design View
> change the column format to the following order
> From top to bottom – ‘ID’, ‘Location’, ‘Zip Code’, ‘Rank’, ‘Distance’
> Delete ‘State’ and “Co” columns
> Close Design View and click ‘Yes’ when it asks if you would like to save. 
> Open the new table (ZipRouting) in Datasheet View & delete the last 3 rows (only if you didn’t delete them in the text file).

8.Append Licensee Zips to “ZipRouting” Table 
> Open the “LicenseeZips” table in datasheet view
> Copy all records from and “LicenseeZips” table 
> Paste to the “ZipRouting” table.
> Save “ZipRouting” Table 
> Close Microsoft Access

9.Copy the ZipRoutings.mdb
> FROM: \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\
> TO: \\hertz289\HLE_Routing\In

10.Create new Backup of ZipRoutings Table
> Open the “PhoneRoutings” Database (click below link to open file) \\hertz200\FCG\Advanced System Back Office\FoneRoutings\PhoneRoutings.mdb
> Delete “ZipRoutings_Backup” table 
> Rename “ZipRoutings” table to “ZipRoutings_Backup”

11. Import new ZipRouting table from ZipRoutings.mdb to PhoneRoutings.mdb
> From the External Data tab click ‘Saved Imports’
> Select “Import – ZipRoutings (new) table from ZipRoutings.mdb” and click ‘Run’
> Rename the imported “ZipRouting” table to “ZipRoutings”
> Save and Close all access Databases. 

12.Log onto EDiCAR as 16037 (corporate)EDICAR2 (https://edicar.net/2015/Main.aspx)
> Go to Admin
> EXPORT LOCATIONS 
> Check the Export to Excel
> Select “Save As”   \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files\16037\	
> copy and paste to save dialog 
> Select (.xls) format 
> Save as 16037-MMDDYYYY (click yes when asked about compatibility) 

13.Log onto EDiCAR as 16242 (licensee)
> Go to Admin
> EXPORT LOCATIONS 
> Check the Export to Excel
> Save to  \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files\16242\ 
> Save as 16242-MMDDYYYY

14.Open 16037 Excel Spreadsheet with today’s date
> Check excel sheet for any ERRORS (at the top of the opened Excel sheet).
> If any errors, Export again via EDiCAR.
> SORT BY LOCATION (A-Z)
> Delete bottoms rows with alpha locations IDs

15. Open 16242 Excel Spreadsheet with today’s date 
> Check excel sheet for any ERRORS (at the top of the opened Excel sheet).
> If any errors, Export again via EDiCAR.
> SORT BY LOCATION (A-Z)
> Delete last row (OKC 5601 NW Expressway location w/ Alpha codes) 
> Copy and paste all records to 16037 Excel Spreadsheet 
> Reformat the 16037 Spreadsheet 
> Highlight column ZIP (from 16037 Spreadsheet) 
> Right click column >> Format Cells >> select “Special” under “Category” >> select “Zip Code” under “Type” >> Click OK
> Highlight column STREET 2 (from 16037 Spreadsheet)
> Go to Data tab >> Text to Columns >> select “Fixed Width” >> Click Next twice>> select “Text” under “Column data format” >> click Finish
> Change tab name to “Locations” (from 16037 Spreadsheet)
> Save Excel sheet as “Locations.xls” using the below path: \\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files
> Overwrite existing file

16.Close ALL Excel Sheets.

17.Update Locations Hertz Local Edition Website 
> Address: [ http://hertz289.hertz.com/WebResAdmin/LocationsUpdater.aspx ] (Click link to open)
> Click Browse 
> Select Locations.xls from (\\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files) 
> Click Update Locations 
> Should get a message in GREEN as “Process Completed!”

18.Copy the Locations.xls (\\hertz200\fcg\Advanced System Back Office\F Johnson\Zip Routings\Zip Routings\CVS_Files) file to \\hertz200\FCG\HLE\EDI Routing Tables.  Rename as Hertz Locations (w/ date) – example. “Hertz Locations 2016-02-25.xls”