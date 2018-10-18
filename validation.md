## VALIDATION STRATEGIES

When evaluating machine learning models, the validation step helps you find the best parameters for your model while also preventing it from becoming overfitted.

Vita supports the [hold-out strategy][tvt] (aka *one round cross-validation* or *conventional validation*) and [DSS][dss] (that is not just/exactly a validation strategy).


### Hold-out validation

We randomly assign data points to two sets, usually called the *training set* and the *validation set*. The size of each of the sets is arbitrary although typically the validation set is smaller than the training set.

We then train (build a model) on the first set and validate on the second one.

More to the point, when performing `R` evolutionary runs, the same training set is used for each run obtaining `R` solutions (one solution per run). The validation dataset is used to compare their performances and decide which one to take.


### DSS

The algorithm involves randomly selecting a target number of examples from the available dataset with a bias.

Periodically (usually every generation) selected examples are assigned to the *training set*, so that an example is more likely to be selected if it's difficult or hasn't been selected for several generations.

The current generation of the population is then evaluated against this subset instead of the entire set.

DSS performs very well on a large dataset. Benefits include:

- much less CPU time;
- much smaller population and thus less memory needed;
- better generalisation;
- greater pressure to find optimal solutions.


## Default behaviour

Following the principle of less astonishment, the framework doesn't automatically perform validation unless explicitly instructed to do so.



[dss]: https://github.com/morinim/vita/wiki/bibliography#7
[tvt]: https://en.wikipedia.org/wiki/Training,_test,_and_validation_sets