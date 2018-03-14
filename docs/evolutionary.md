# Package randopt.experiment.evolutionary Documentation

## Class Evolutionary
Description:
    Selects the best `elite_size` results according to `fitness()` from
    the current experiment. Uniformly samples one of them as a parent, and
    perturbs it using the experiment's samplers.

    Note that in order to change parent, you should call experiment.sample_parent()

Parameters:
    experiment - experiment to wrap
    elite_size - number of results to consider as parents
    fitness - function to determine fitness of result

Return type:
    n/a

Example:
    evo = Evolutionary(experiment)
    evo.sample_parent()
    evo.sample_all_params()
    evo.add_result(loss(evo.params))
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
    Generates a randomly sampled value for given parameter, which is
    a sampled perturbation plus the value of the current parent.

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



Similar to Experiment.sample_all_params() but the parent is
re-sampled first.


### sample\_parent
```py

def sample_parent(self)

```



Description:
    Sets and returns a parent from currently available results.

Parameters:
    n/a

Return type:
    The parent, as an OptResult

Example:
    evo.sample_parent()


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

def top(self, count, fn=<function <lambda> at 0x10808d158>)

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

def top(self, count, fn=<function <lambda> at 0x10808d158>)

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




## Class OptResult
OptResult(value, params)


