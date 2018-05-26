Welcome to the Movie-Rating-Using-R- wiki!

In this project we focus some basic Visualization tools in R.
Movies Rating data set provided by Training Institute.
Data Set Explanation:
columns names 
str:
Film          : Factor w/ 562 levels "(500) Days of Summer ",..: 1 2 3 4 5 6 7 8 9 10 ...
 $ Genre         : Factor w/ 7 levels "Action","Adventure",..: 3 2 1 2 3 1 3 5 3 3 ...
 $ CriticRating  : int  87 9 30 93 55 39 40 50 43 93 ...
 $ AudienceRating: int  81 44 52 84 70 63 71 57 48 93 ...
 $ BudgetMillions: int  8 105 20 18 20 200 30 32 28 8 ...
 $ Year          : int  2009 2008 2009 2010 2009 2009 2008 2007 2011 2011 .....

Basic:-
500) Days of Summer :  1   Action   :154   Min.   : 0.0   Min.   : 0.00   Min.   :  0.0   Min.   :2007  
 10,000 B.C.          :  1   Adventure: 29   1st Qu.:25.0   1st Qu.:47.00   1st Qu.: 20.0   1st Qu.:2008  
 12 Rounds            :  1   Comedy   :172   Median :46.0   Median :58.00   Median : 35.0   Median :2009  
 127 Hours            :  1   Drama    :101   Mean   :47.4   Mean   :58.83   Mean   : 50.1   Mean   :2009  
 17 Again             :  1   Horror   : 49   3rd Qu.:70.0   3rd Qu.:72.00   3rd Qu.: 65.0   3rd Qu.:2010  
 2012                 :  1   Romance  : 21   Max.   :97.0   Max.   :96.00   Max.   :300.0   Max.   :2011  
 (Other)              :556   Thriller : 36                                                               
In this data we observe that, Action Movies has more Audience Rating as compare to other movies.  