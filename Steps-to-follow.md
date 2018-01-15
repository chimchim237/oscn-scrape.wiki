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
