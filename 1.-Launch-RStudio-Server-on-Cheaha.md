## Server configurations

Login to Cheaha, create an RStudio server instance. 

In the "Environment Setup", please enter 

```
module load miniconda
```

It's recommended to have at least 8 CPU cores, 32 GB RAM in total.

Here are some recommended settings:

|CPU cores|RAM (GB) per core $^{*}$ |
|--------:|:---------------:|
|        2|   8 (4)         |
|        4|   8 (4)         |
|        8|   4 (2)         |
|       16|   8 (1)         |
|       32|   1 (1)         |

$^{*}$: Recommended RAM (minimal RAM)

Once the server finishes set up, open the RStudio session.

## RStudio configurations

> Please make sure you follow the following steps to configure RStudio to ensure the performance.

Once you RStudio is opened, go to navigation bar, choose `Tools > Global Options > General`

* De-select option `Restore .RData into workspace at startup`;
* In `Save workspace to .RData on exit:`, select `Never`.
* Click on `OK` to apply changes

<div>

<img src="https://github.com/rave-ieeg/rave-cheaha/assets/8163576/56d04eee-c02a-48cd-a896-6a4a178c1fd0" width="500">

<img src="https://github.com/rave-ieeg/rave-cheaha/assets/8163576/bcc7b10f-0879-4b7c-bded-0aa49dac2ad1" width="250">

</div>
