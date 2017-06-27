To add another statistic you need to
* Create a class that derives from `sma.SMAStatistic`, and implement `getName()` and `getStatistics(Alignment data)`. See [MultinomialLikelihood](https://github.com/rbouckaert/SMA/blob/master/src/sma/MultinomialLikelihood.java) for an example.
* Update BEAUti template by adding it to the templates/SMA.xml file (next to the `statistic` element with `spec="sma.MultinomialLikelihood"`) so it becomes available to BEAUti users.
