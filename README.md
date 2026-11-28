About ciel-feedstock
====================

Feedstock license: [BSD-3-Clause](https://github.com/duyhieubui/ciel-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/fossi-foundation/ciel

Package license: Apache-2.0

Summary: Manager for open-source process design kits

Development: https://github.com/fossi-foundation/ciel

Current build status
====================


<table><tr>
    <td>All platforms:</td>
    <td>
      <a href="https://github.com/duyhieubui/ciel-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/duyhieubui/ciel-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-ciel-green.svg)](https://anaconda.org/duyhieu/ciel) | [![Conda Downloads](https://img.shields.io/conda/dn/duyhieu/ciel.svg)](https://anaconda.org/duyhieu/ciel) | [![Conda Version](https://img.shields.io/conda/vn/duyhieu/ciel.svg)](https://anaconda.org/duyhieu/ciel) | [![Conda Platforms](https://img.shields.io/conda/pn/duyhieu/ciel.svg)](https://anaconda.org/duyhieu/ciel) |

Installing ciel
===============

Installing `ciel` from the `duyhieu/label/conda-forge` channel can be achieved by adding `duyhieu/label/conda-forge` to your channels with:

```
conda config --add channels duyhieu/label/conda-forge
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install ciel
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install ciel
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add ciel
# for installing globally
pixi global install ciel
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `ciel` available on your platform:

<details>
<summary>With conda</summary>

```
conda search ciel --channel duyhieu/label/conda-forge
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search ciel --channel duyhieu/label/conda-forge
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search ciel --channel duyhieu/label/conda-forge
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search ciel --channel duyhieu/label/conda-forge

# List packages depending on `ciel`:
mamba repoquery whoneeds ciel --channel duyhieu/label/conda-forge

# List dependencies of `ciel`:
mamba repoquery depends ciel --channel duyhieu/label/conda-forge
```

</details>




Updating ciel-feedstock
=======================

If you would like to improve the ciel recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`duyhieu` channel, whereupon the built conda packages will be available for
everybody to install and use from the `duyhieu` channel.
Note that all branches in the duyhieubui/ciel-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@duyhieubui](https://github.com/duyhieubui/)

