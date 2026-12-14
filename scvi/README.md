# Container information

| | |
| :--------------: | :------------- |
|**Name** | scVI-tools |
| **Description** | Deep probabilistic analysis of single-cell and spatial omics data |
| **URL/repo** | https://github.com/scverse/scvi-tools |
| **URL/container** | https://quay.io/repository/cellgeni/scvi |
| **Version(s)** | `1.1.2`, `1.3.2`, `1.3.3` |

## resolVI

resolVI is not a separate package: it ships inside scvi-tools as [`scvi.external.RESOLVI`](https://docs.scvi-tools.org/en/1.3.3/api/reference/scvi.external.RESOLVI.html) (since 1.3.0). Use the `1.3.2` or `1.3.3` image:

```python
from scvi.external import RESOLVI
```
