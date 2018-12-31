# Paper presentations
* Nov 3, 2017 Rapid Sampling for Visualizations with Ordering Guarantees, VLDB 2015, http://www.vldb.org/pvldb/vol8/p521-kim.pdf
* Nov 3, 2017 A Fast Graphical Javascript Library: Desk.gl https://uber.github.io/deck.gl/#/ by Qiushi
* Oct 18, 2017 Introduce [Incrementally visualization algorithms](http://data-people.cs.illinois.edu/papers/incvisage-paper.pdf) (I’ve Seen “Enough”: Incrementally Improving Visualizations to Support Rapid Decision Making) by Hao
* Oct 11, 2017 Introduce Hashedcubes [paper](http://ieeexplore.ieee.org/document/7539326/) (Hashedcubes: Simple, Low Memory, Real-Time Visual Exploration of Big Data) by Te-Yu
* Oct 6, 2017 Introduce [Tableau](https://www.tableau.com/) [paper](https://research.tableau.com/paper/improving-user-response-times-tableau) (On Improving User Response Times in Tableau, SIGMOD 2015) by Taewoo
* Sep 29, 2017 Introduce [Kylin](http://kylin.apache.org/) by Jianfeng

# References to big data visualization

## Massive data visualization analysis - analysis of current visualization techniques and main challenges for the future

Download link: https://ieeexplore.ieee.org/abstract/document/7975704

This paper lists a few big data viz tools including D3, Tableau and so on. Those tools introduced in the paper that we are not that familiar with are:

* Google Fusion Tables. This is a good introduction video about it: https://www.youtube.com/watch?v=5l7IyS3u4w8 . It will be discontinued soon (https://support.google.com/fusiontables/answer/9185417?hl=en).
* Quadrigam. A data viz company somehow similar to Tableau but it is based on Spain. It’s interactive. Demos are at http://www.quadrigram.com/gallery/
* Datawrapper. Similar to Tableau and Quadrigam. Demos are at https://www.datawrapper.de/

Though the above tools are claimed to be for big data, in fact, it is still static and small compared to what we want to do.

For example, the above tools focus on the rendering part. The input could be the number of people in each country which is stored in an Excel file, and then a heat map or count map is generated accordingly. And our target is to analyze dynamic data based on the fact that people are born and die every day, and we want to know the number of people born in each town each week.
