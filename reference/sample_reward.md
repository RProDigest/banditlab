# Draw one reward from an environment

The generic used by the experiment engine to generate rewards. It is
exported so that authors of new environment classes can provide methods;
most users never call it directly.

## Usage

``` r
sample_reward(environment, arm, ...)
```

## Arguments

- environment:

  A `bandit_environment` object.

- arm:

  One arm name belonging to the environment.

- ...:

  Reserved for future methods.

## Value

A single finite numeric value: the reward observed for one pull of
`arm`. It is 0 or 1 for a
[`bandit_bernoulli()`](https://rprodigest.github.io/banditlab/reference/bandit_bernoulli.md)
environment, a real number for a
[`bandit_gaussian()`](https://rprodigest.github.io/banditlab/reference/bandit_gaussian.md)
environment, and the value returned by the sampler for a
[`bandit_custom()`](https://rprodigest.github.io/banditlab/reference/bandit_custom.md)
environment.

## Examples

``` r
env <- bandit_bernoulli(c(a = 0, b = 1))
sample_reward(env, "b")
#> [1] 1
```
