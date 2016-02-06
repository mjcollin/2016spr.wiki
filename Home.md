# ML-oriented Ideas

1. If going to do ML based on images, have to use NN - otherwise have to decide what features to use w/ SVM and SVM is not typical of image classification these days.


## What labels are of interest to determine from collection images? 
AC:

|     | ac:subjectOrientation | ac:subjectPart | dwc:sex | dwc:lifeStage | ac:taxonCount |
| --- | ------------- | -------------- | ------- | ------------- | --------------------- | 
| # |    65181 | ​152717 | na | na | na |
| Values| herbarium specimen dorsal ventral lateral left right anterior posterior unspecifed (>1000) | herbarium sheet body plant whole organism head wings mesosoma metasoma (>1000) | | | |

Example of query for value distribution: http://search.idigbio.org/v2/summary/top/media/?top_fields=[%22data.ac:subjectOrientation%22]&count=100

Example of query for how many exist: http://search.idigbio.org/v2/search/media/?mq={%22data.ac:subjectOrientation%22:{%22type%22:%22exists%22}}

Not a whole lot there either in terms of AC fields or in terms of training data.