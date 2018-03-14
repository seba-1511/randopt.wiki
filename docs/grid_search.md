# Package randopt.experiment.grid_search Documentation

## Class Choice
None
### get\_state
```py

def get_state(self)

```



### sample
```py

def sample(self)

```



### seed
```py

def seed(self, seed_val)

```



### set\_state
```py

def set_state(self, state)

```





## Class Experiment
Description:
    Initializes experiment

Parameters:
    name - name of experiment
    params - dicitionary of parameter names to their random sampling functions

Return type:
    n/a

Example:
    e = ro.Experiment('neuralnet_ftp', {
        'batch_size' : ro.Uniform(low=5.0, high=150.0, dtype='int'),
        'iterations': ro.Normal(mean=1000.0, std=150.0, dtype='int'),
        'learning_rate' : ro.Uniform(low=0.0001, high=0.01, dtype='float'),
    })
### add\_result
```py

def add_result(self, result, data=None)

```



Description:
    Generates a randomly sampled value for all specified parameters

Parameters:
    result - resultant value
    data - dict of {result_name: value}

Return type:
    n/a

Example:
    e.add_result(loss)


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


### sample
```py

def sample(self, key)

```



Description:
    Generates a randomly sampled value for given parameter

Parameters:
    key - name of randomly sampled parameter

Return type:
    Value of randomly generated value for specified sampler

Example:
    e.sample('iterations')


### sample\_all\_params
```py

def sample_all_params(self)

```



Description:
    Generates a randomly sampled value for all specified parameters

Parameters:
    n/a

Return type:
    self.current

Example:
    e.sample_all_params()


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

def top(self, count, fn=<function <lambda> at 0x10c0a3158>)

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

def top(self, count, fn=<function <lambda> at 0x10c0a3158>)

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




