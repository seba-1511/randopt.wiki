## Class BetaVariate
Description:

    Generates a randomly sampled value with specified mean and std based on a Beta distribution

Parameters:

    * alpha - alpha of beta distribution
    * beta - beta of beta distribution
    * dtype - data type (float by default)

Return type:

    n/a

Example:

    randopt.BetaVariate(alpha=1,beta=1,dtype='float')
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





## Class Constant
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





## Class ExpoVariate
Description:

    Generates a randomly sampled value with lambda based on an exponential distribution

Parameters:

    * lam - lambda of exponential distribution (one divided by desired mean)
    * dtype - data type (float by default)

Return type:

    n/a

Example:

    randopt.ExpoVariate(lam=1, dtype='float')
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





## Class Gaussian
Description:

    Generates a randomly sampled value with specified mean and std based on a Gaussian distribution

Parameters:

    * mean - mean of Gaussian
    * std - standard deviation of Gaussian
    * dtype - data type (float by default)

Return type:

    n/a

Example:

    randopt.Gaussian(mean=0.0, std=1.0, dtype='float')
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





## Class LognormVariate
Description:

    Generates a randomly sampled value with specified mean and std based on a Log normal distribution

Parameters:

    * mean - mean of Lognormal
    * std - standard deviation of Lognormal
    * dtype - data type (float by default)

Return type:

    n/a

Example:

    randopt.LognormVariate(mean=0.0, std=1.0, dtype='float')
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





## Class Normal
Description:

    Generates a randomly sampled value with specified mean and std based on a Gaussian distribution

Parameters:

    * mean - mean of Gaussian
    * std - standard deviation of Gaussian
    * dtype - data type (float by default)

Return type:

    n/a

Example:

    randopt.Gaussian(mean=0.0, std=1.0, dtype='float')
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





## Class ParetoVariate
Description:

    Generates a randomly sampled value with alpha based on the Pareto distribution

Parameters:

    * alpha - alpha of Pareto distribution (shape parameter)
    * dtype - data type (float by default)

Return type:

    n/a

Example:

    randopt.ParetoVariate(alpha=1,dtype='float')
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





## Class Sampler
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





## Class Truncated
Given a sampler, truncates the distribution between low and high.
If None, not truncated.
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





## Class Uniform
Description:

    Generates a randomly sampled value from low to high with equal probability.

Parameters:

    * low - minimum value
    * high - maximum value
    * dtype - data type (float by default)

Return type:

    n/a

Example:

    randopt.Uniform(low=-1.0, high=1.0, dtype='float')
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





## Class WeibullVariate
Description:

    Generates a randomly sampled value with specified mean and std based on a Weibull distribution

Parameters:

    * alpha - alpha of Weibull distribution (scale parameter)
    * beta - beta of Weibull distribution (shape parameter)
    * dtype - data type (float by default)

Return type:

    n/a

Example:

    randopt.WeibullVariate(alpha=1,beta=1,dtype='float')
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





