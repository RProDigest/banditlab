# Re-exported generics

[`as_tibble()`](https://tibble.tidyverse.org/reference/as_tibble.html)
is re-exported from the tibble package and
[`autoplot()`](https://ggplot2.tidyverse.org/reference/autoplot.html)
from ggplot2 so that `banditlab` results can be converted and plotted
without attaching those packages explicitly.

## Value

[`as_tibble()`](https://tibble.tidyverse.org/reference/as_tibble.html)
returns a tibble (class `tbl_df`); for a `bandit_result`, see
[`as_tibble.bandit_result()`](https://rprodigest.github.io/banditlab/reference/as_tibble.bandit_result.md)
for its contents.
[`autoplot()`](https://ggplot2.tidyverse.org/reference/autoplot.html)
returns a ggplot object; for a `bandit_result`, see
[`autoplot.bandit_result()`](https://rprodigest.github.io/banditlab/reference/autoplot.bandit_result.md).
Otherwise both behave exactly as documented in their original packages,
[`tibble::as_tibble()`](https://tibble.tidyverse.org/reference/as_tibble.html)
and
[`ggplot2::autoplot()`](https://ggplot2.tidyverse.org/reference/autoplot.html).
