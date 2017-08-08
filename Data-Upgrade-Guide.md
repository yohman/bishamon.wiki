Bishamon radiation data gets updated regularly.  Dr. Jun Goto from Niigata University compiles the data measured by city officials in Minamisoma as a single zipped file.  These are the steps necessary to update the website with a new release of data:

# Part 1: Upload the data to Fusion Tables
put the data in /Volumes/Inetpub/Mapshare/bishamon_original/data/2013 (or equilvalent year)
unzip (if on a Mac, use terminal to unzip)
You will get 7 files: 

* Output0.csv (50 meter resolution grids)
* Output1.csv (100 meter)
* Output2.csv (200m)
* Output3.csv (400m)
* Output4.csv (800m)
* Output5.csv (1600m)
* Output6.csv (3200m)

Upload these files one by one (by creating a new fusion table and importing as csv) to the Bishamon Fusion Table repository:

username: 2011bishamon@gmail.com
password:  xxxxxxxxxxxx


For each uploaded file, click on the “share” button (top right) and under “Who has access”, select “anyone with a link”

For each file, note the table id by going to File, About this table


# Part 2: Update web files

As of 2016, Bishamon code has been migrated to GitHub:

https://github.com/yohman/bishamon 

1. Open GitHub Desktop
1. Clone it locally
1. Open index.html, in about line 140 and 170, add additional dropdown options for new date.  Ex:
```html
<li id="dropdown-2014_08"><a href="#" id="right_radio-2014_08" >2014年 8月</a></li>
```
1. Open js/Bishamon.GridLayer.js
1. Add the appropriate rows to the _layers object.  Ex:

```js
          '3200': {
                'timeIds' : {
                    '2011_Q4' : 3431586, 
                    '2012_01' : 3439381,
                    '2012_02' : 3439392,
                    '2012_03' : 3447784,
                    '2012_Q1' : 3448839,
                    '2012_08' : 5116624,
                    '2012_Q3' : 5417690,
                    '2013_Q1' : 20133200,
                    '2013_09' : 2013093200,
                    '2014_08' : 2014083200
                }
            }, 
            '1600' : {
                'timeIds' : {
                    '2011_Q4' : 3432120, 
                    '2012_01' : 3440149,
                    '2012_02' : 3440067,
                    '2012_03' : 3448832,
                    '2012_Q1' : 3448255,
                    '2012_08' : 5116625,
                    '2012_Q3' : 5418950,
                    '2013_Q1' : 20131600,
                    '2013_09' : 2013091600,
                    '2014_08' : 2014081600
                }
            }, 

```

Add the appropriate fusion table ID’s.  (Output0 = 50, Output6 = 3200)
```js
// updated again 2014 08 08
2014083200   : "10zaY6cALxD3ZAYMvAw-Yv6GXRiz1EPyWQXSXiSbV", 
2014081600   : "10zaY6cALxD3ZAYMvAw-Yv6GXRiz1EPyWQXSXiSbV",
201408800    : "10zaY6cALxD3ZAYMvAw-Yv6GXRiz1EPyWQXSXiSbV",
201408400    : "10zaY6cALxD3ZAYMvAw-Yv6GXRiz1EPyWQXSXiSbV",
201408200    : "10zaY6cALxD3ZAYMvAw-Yv6GXRiz1EPyWQXSXiSbV",
201408100    : "10zaY6cALxD3ZAYMvAw-Yv6GXRiz1EPyWQXSXiSbV",
20140850     : "10zaY6cALxD3ZAYMvAw-Yv6GXRiz1EPyWQXSXiSbV"
```

Change the default date. Open Bishamon.js, change line 152:
```js
//default date for map1
var map1date = "2016";
var map2date = "2012_Q1";
```

* Back to GitHub, commit and sync
* Remove project from GitHub Sidebar
* Connect Finder to network drive
* smb://vizsla.oit.ucla.edu/inetpub/sandbox
* Delete the Bishamon folder. If paranoid about this, copy the contents into Bishamon2 folder
* In GitHub, clone the bishamon project into the sandbox folder



