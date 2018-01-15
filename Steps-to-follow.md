For this scraper, we are going to need to go through several steps in order to collect a list of cases that contain a specific keyword. In this example, I'll use the keyphrase, 'ASSAULT ON POLICE OFFICER'. In order to list all instances of this phrase, you would first need to have the OSCN database provide a list cases, such as:

http://www.oscn.net/dockets/Results.aspx?db=alfalfa&FiledDateL=11%2F01%2F2017&FiledDateH=11%2F30%2F2017

In this URL, you can provide the county:
`db=alfalfa`

and and date range:
`FiledDateL=11%2F01%2F2017`
`FiledDateH=11%2F30%2F2017`
(this tells the OSCN db to list all cases filed after 11/01/2017, and before 11/30/2017)

In this example, you can see that the database gives back a list of cases:
![oscn search results](https://codefortulsa.files.wordpress.com/2018/01/screenshot-2018-1-15-oscn-search-results.png)

as you can see, there are several duplicates.
There are also several case types where 'ASSAULT ON POLICE OFFICER' would be completely irrelevant. Such a phrase is very unlikely to appear on a tax review, or drivers license filing, or the record for a marriage license.

So with this list, we need to:
1. Only follow links that start with CM- or CF-
2. Don't follow a case more than once.
3. Alter the URL so that you can search for a new date range, and/or a new county.
4. Repeat.

Once you get a list of cases to follow, the URL for a case is quite easy. We've got a new URL:

http://www.oscn.net/dockets/GetCaseInformation.aspx?db=alfalfa&number=CM-2017-00145

The county is provided by `db=alfalfa` and the case number is provided by `number=CM-2017-00145`

At this URL, we would search for our phrase. Where this URL only has the word Assault, 
http://www.oscn.net/dockets/GetCaseInformation.aspx?db=alfalfa&number=CM-2017-00145

you can see in this result, under counts, that we find our result 'ASSAULT ON POLICE OFFICER':
http://www.oscn.net/dockets/GetCaseInformation.aspx?db=alfalfa&number=CM-2017-00148&cmid=99656

When compiling the results of our search, we need to include (store a record of) cases with positive results, and reject (do not store) all other cases.