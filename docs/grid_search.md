# randopt.experiment.grid_search Documentation

## Class GridSearch
Performs a grid-search on the parameters of a given experiment.

Only accepts `Choice` as parameter sampler.
### add\_result
```py

def add_result(self, *args, **kwargs)

```



Same as Experiment.add_result but also refreshes the index.


### all\_results
```py

def all_results(self)

```



Description:
    Iterates through all previous results in no specific order

Parameters:
    n/a

Return type:
    iterator

Example:
    for res in e.all_results():
        print res.value


### maximum
```py

def maximum(self)

```



Description:
    Returns the maximum result after experimentation

Parameters:
    n/a

Return type:
    Maximum result

Example:
    e.maximum()


### minimum
```py

def minimum(self)

```



Description:
    Returns the minimum result after experimentation

Parameters:
    n/a

Return type:
    Minimum result

Example:
    e.minimum()


### refresh\_index
```py

def refresh_index(self)

```



Description:
    Rebuilds the index of all executed experiments.

Arguments:
    n/a

Returns:
    n/a

Example:
    gs.refresh_index()


### sample
```py

def sample(self, key)

```



Given current params, choose the experiment that will fill the index

TODO: This function is O(3n), but could be O(n).


### sample\_all\_params
```py

def sample_all_params(self)

```



Similar to Experiment.sample_all_params()

Returns the first configuration that has been executed less times than
the others.


### save\_state
```py

def save_state(self, path)

```



Description:
    Saves the state of the random variables into a file

Parameters:
    path - target filepath

Return type:
    n/a

Example:
    e.save_state(states/curr_state.pk)


### seed
```py

def seed(self, seed)

```



Description:
    Manually set a seed value

Parameters:
    seed : integer

Return type:
    n/a

Example:
    e.seed(1234)


### set
```py

def set(self, key, value)

```



### set\_state
```py

def set_state(self, path)

```



Description:
    Sets the state of random variables from a file

Parameters:
    path - target filepath

Return type:
    n/a

Example:
    e.set_state(states/curr_state.pk)


### top
```py

def top(self, count, fn=<function <lambda> at 0x102adc0d0>)

```



Description:
    Returns the top count best results. By default, minimum

Parameters:
    count - integer
    fn=leq,geq - optional, set to geq for maximal values

Return type:
    dictionary of parameters

Example:
    e.top(3)




