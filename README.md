Headline analysis of The Guardian’s and The New York Times’ coverage of anti-semitism and Islamophobia  — October 7, 2023 to December 1, 2026

This repository contains data, analytic code, and findings that support portions of Assignment 2 of Lylla Younes’ Advanced Data Reporting class, “published” December, 2026. Please read that article, which contains important context and details, before proceeding.

Data
This analysis uses data I scraped from The New York Times and the Guardian using the outlets’ APIs. Each spreadsheet contains a months’ worth of headlines from each outlet since October 7th, 2023. The last month of data, for November 2026, includes headlines from December 1st, 2026.

The spreadsheets come from the following sources:

The Guardian:
guardian2_year_month.json: Raw data of The Guardian’s coverage for that month
Each of the spreadsheets contain, among others, the following columns relevant to the analysis:

-Outlet
-Date
-Category
-Is_opinion (is it an opinion piece?)
-URL
-Headline
-Summary (one line subhead)

The New York Times:
nyt2_year_month.json: Raw data of The New York Times’ coverage for that month
Each of the spreadsheets contain, among others, the following columns relevant to the analysis:

-Outlet
-Date
-Category
-Is_opinion (is it an opinion piece?)
-URL
-Headline
-Summary (one line subhead)

All of the headlines for both outlets are compiled in one sheet titled “article_headlines.csv”.




Methodology
The notebook NYT-Guardian-analysis.ipynb performs the following analyses:

Part 1: Scraping the data
First, I had to acquire the data. I requested API keys from each outlet, then set parameters to scrape for both outlets’ coverage since October 7th, 2023 through November 2026 (considering that I conducted the scrape in December) that include the topics “Israel”, “Gaza”, “Palestin” (to include all variations of the word), “Hamas”, “West Bank”, and “Hezbollah”.

Then, I defined the parameters of the scrape for the outlet, date, pub date, headline, the date, the one-line subhead, and a category to determine if the article is an opinion piece or not (categorized as editorial, letter, or op-ed), and the URL. I wrote a timer for the scrape to prevent myself from getting blocked from the New York Times, which had more limitations than The Guardian. I did the same for The Guardian. 

On an initial scrape to see what a general scrape with no defined parameters would produce, the New York Times API gave me just a headline and a summary while The Guardian provided the full article copy. This defined the scope of my project, which had originally been to analyze the full text of all scrapped articles for terms, rather than just a headline analysis.

Then, I saved all the data into one spreadsheet titled “articles_headlines.csv”.

Part 2: Analysis

First, I did an analysis excluding opinion pieces. Using spacy, I created a list of terms for anti-semitism and Islamophobia. To do this, I went through 200-300 headlines to add to my dictionary of terms to include as much of the coverage as possible. My dictionary terms included:

"ANTISEMITISM": ["antisemitic", "anti-semitic", "antisemitism", "anti-semitism",
                     "antisemite", "antisemites", "anti-semite", "anti-semites",
                     "anti-jewish", "pro-Hamas", "hatred of jews", "hate against jews", "attacks on jews",
                     "targeting jews", "holocaust denial", "holocaust denier",
                     "holocaust deniers", "blood libel", "swastika", "swastikas", "pogrom"]

And

"ISLAMOPHOBIA": ["islamophobia", "islamophobic", "anti-muslim",
                     "anti-Palestinian", "anti-Palestine", "anti-arab", "apartheid", "genocide", "ethnic cleansing", "war crimes", "crimes against humanity", "occupied", "occupation", "settlements"]

Then, I used pandas to read the main “articles_headlines.csv” spreadsheet to scan for these terms, dropping opinion.

A quick analysis produced these results:

outlet                   Guardian      NYT
headlines                 7911.00  6822.00
antisemitism               118.00    53.00
islamophobia               242.00    86.00
antisem_per_1000            14.92     7.77
islamo_per_1000             30.59    12.61
antisem_to_islamo_ratio      0.49     0.62

Then, I ran an analysis to include opinion pieces:

headlines  antisemitism  islamophobia  \
version        outlet                                            
News only      Guardian       7911           118           242   
               NYT            6822            53            86   
News + opinion Guardian       8946           135           303   
               NYT            7446            54           102   

                         antisem_per_1000  islamo_per_1000  
version        outlet                                       
News only      Guardian              14.9             30.6  
               NYT                    7.8             12.6  
News + opinion Guardian              15.1             33.9  
               NYT                    7.3             13.7   

It was interesting to see the New York Times’ coverage of antisemitism fall after including opinion but I believe that this demonstrates the limit of a headline only test. After looking at a pivot table of all the opinion headlines for both outlets, I determined that scanning for these specific terms would not help nail down what kind of coverage is being conducted in opinion pieces, thus I excluded the opinion analysis from the story.

Outputs
The notebooks output this spreadsheet which contains charts of my headline analysis for The New York Times and The Guardian coverage since October 7, 2023.

Running the analysis yourself
You can run the analysis yourself. To do so, you'll need the following installed on your computer:
Pandas
Requests
Spacy
Matplotlib
Python 3
The Python libraries specified in requirements.txt

Licensing
All code in this repository is available under the MIT License. The data file in the output/ directory is available under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. All files in the data/ directory are released into the public domain.

Feedback / Questions?
Contact Nancy Jiang at nancy.jiang10@journalism.cuny.edu.
