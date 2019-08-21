# Importing the Popular Iris Dataset

I imported the Iris dataset as a public Dolt repository to DoltHub. You can see it here:

https://beta.dolthub.com/repositories/Liquidata/classified-iris-measurements

And clone it with:

```dolt clone Liquidata/classified-iris-measurements```

Here is what I did.

1. I dowloaded the dataset from here: https://archive.ics.uci.edu/ml/machine-learning-databases/iris/

2. I opened that .data file up, noticed it was a CSV, didn't have any headers on the rows, and had no obvious primary key.

3. I renamed the file iris.csv and imported the .csv file into Google sheets

4. I added column headers sepal_length, sepal_width, petal_length, petal_width, and class

5. I added a column named measurement_id and made it sequentially increase as the primary key[^1]

6. I created a new directory named iris-classified-measurements and cd to it

7. I exported the sheet I created as a CSV to that directory

8. ```dolt init```

9. I need to create a table and some of the values in it are not strings and I know import will make everything a string so I create a table using SQL.
```
CREATE TABLE `classified_measurements` (
  `measurement_id` int,
  `sepal_length` float,
  `sepal_width` float,
  `petal_length` float,
  `petal_width` float,
  `class` varchar(255),
  primary key (`measurement_id`)
);
```
So, I ran ```dolt sql -q  'CREATE TABLE {Insert above}'```

10. I ran dolt schema to make sure I got what I wanted

11. I then imported the data with ```dolt table import -u classified_measurements iris-dolt.csv```

12. I then ran ```dolt sql -q 'select * from classified_measurements'``` to make sure the data was imported correctly

13. I then commited my changes by running ```dolt add .``` and ```dolt commit -m "Imported very popular classified Iris measurement dataset"```

14. I then went to beta.dolthub.com and created a public dataset named classified-iris-measurements under the Liquidata organization 

15. I went back to my shell and set up DoltHub as my remote: ```dolt remote add origin Liquidata/classified-iris-measurements```

16. I pushed master to remote: ```dolt push origin master```

[^1]: I debated making the primary key a hash of the five values or a sequentially increasing integer. Dolt uses primary key to detect conflicts. So if this dataset changes, say 50 more measurements are added. If I download that new dataset, I need to make sure the current measurements are labeled 1-150 in the exact same way and the new 50 measurements get new measurement ids. That likely means the data needs to be sorted in the exact same way which may be unlikely as this file seems sorted by class. It would be a bit of effort to reimport that new dataset because of this. So, the hash method would protect against this because the key would just be the product of all 5 other columns but I could not have duplicate rows. Because this is a supervised learning dataset, I know duplicate rows are useful so I opted for measurement id.