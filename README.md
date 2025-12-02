<p align="right">
  <a href="README_cn.md">查看中文版本</a>
</p>

# Intelligent No-Route Optimizer (for ocserv)
### FP-Aware CIDR Compression for China IPv4 Split-Routing

This project provides an **intelligent, tunable, false-positive–aware CIDR compression engine** for generating highly accurate `no-route` lists for **ocserv** (OpenConnect VPN server).  
It is designed for split-tunnel VPN setups where:

- Chinese IPv4 addresses (CHNRoute) should **NOT** enter the VPN tunnel
- Everything else should **use** the VPN tunnel by default

Unlike projects that aggressively merge everything into `/11`–`/12` networks (which causes huge false-positive leakage), this optimizer provides:

- **Fine-grained control** over how aggressively to merge  
- A tunable **FP penalty**, letting you choose your preferred trade-off  
- A target line count (e.g., ≈180–200 lines)  
- Near-zero FP mode if you want maximum routing safety  
- A recursive algorithm to exclude the VPN server’s own LAN without breaking access  

This is the **first FP-aware, metrics-based no-route optimizer** for ocserv.

---

# Features

### Tunable FP/FN trade-off  
A single parameter `fp_penalty` adjusts how aggressively the algorithm merges CIDRs:

- **Low penalty** → maximize CN coverage (higher TPR)  
- **High penalty** → minimize false positives (lower FPR)  
- **Very high penalty** → strict zero-FP mode  

### Automatic delegated CN IPv4 fetch  
The script downloads all RIR delegated stats:

```
afrinic, apnic, arin, lacnic, ripe
```

Filters them for `ipv4 | CN`, converts them to CIDRs, and collapses them.

### Intelligent merge vs drop  
Each iteration evaluates two possible actions:

1. **Merge** two neighbouring CIDRs  
2. **Drop** one CIDR entirely  

Using:

```
merge_cost = extra_false_positives * fp_penalty
drop_cost  = lost_true_positives
````

This makes the optimizer behave like a classifier threshold.

### Full metrics reporting  
Every output list is evaluated with:

- TP, FP, FN, TN  
- TPR, FNR, FPR, TNR  
- PPV, NPV  

These metrics are computed by interval comparison across the entire IPv4 space.

### Visualization  
A built-in plot shows how TPR/FPR behaves as the list shrinks.

### Reserved traffic handling  
Certain address ranges should never enter the VPN tunnel:

- 0.0.0.0/8  
- CGNAT  
- loopback  
- link-local  
- docs  
- multicast  
- private RFC ranges  

Additionally:

### Excluding the VPN server’s LAN  
If the VPN server lives inside `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16`,  
you **cannot** blindly add the entire private range into `no-route`, or you would break access to the server itself.

To solve this, we use:

## Recursive range exclusion

```python
def split_excluding(parent, hole):
    if not parent.overlaps(hole): return [parent]
    if hole.network_address <= parent.network_address \
        and hole.broadcast_address >= parent.broadcast_address:
        return []
    if parent.prefixlen == 32:
        return []
    children = list(parent.subnets(prefixlen_diff=1))
    result = []
    for child in children:
        result.extend(split_excluding(child, hole))
    return result
````

This produces **the largest possible left/right networks** that avoid covering the server.

We then re-optimize these remaining LAN segments using a high FP penalty to keep them compact.

---

# Benchmark: Effect of FP Penalty

| fp_penalty | TP          | FP          | FN          | TN            | TPR          | FNR      | FPR          | TNR      | PPV      | NPV          |
| ---------- | ----------- | ----------- | ----------- | ------------- | ------------ | -------- | ------------ | -------- | -------- | ------------ |
| 0.01       | 342,895,872 | 303,125,248 | 269,312     | 3,648,676,864 | **0.999215** | 0.000785 | 0.076706     | 0.923294 | 0.530781 | **0.999926** |
| 0.02       | 342,403,328 | 290,346,752 | 761,856     | 3,661,455,360 | **0.997780** | 0.002220 | 0.073472     | 0.926528 | 0.541135 | 0.999792     |
| 0.05       | 336,879,872 | 196,452,096 | 6,285,312   | 3,755,350,016 | **0.981684** | 0.018316 | 0.049712     | 0.950288 | 0.631651 | 0.998329     |
| 0.10       | 330,162,944 | 142,744,832 | 13,002,240  | 3,809,057,280 | **0.962111** | 0.037889 | 0.036121     | 0.963879 | 0.698155 | 0.996598     |
| 0.20       | 323,491,840 | 107,472,896 | 19,673,344  | 3,844,329,216 | **0.942671** | 0.057329 | 0.027196     | 0.972804 | 0.750623 | 0.994909     |
| 0.50       | 293,687,296 | 42,905,600  | 49,477,888  | 3,908,896,512 | **0.855819** | 0.144181 | 0.010857     | 0.989143 | 0.872530 | 0.987500     |
| 1.00       | 274,648,064 | 20,526,080  | 68,517,120  | 3,931,276,032 | **0.800338** | 0.199662 | 0.005194     | 0.994806 | 0.930461 | 0.982870     |
| 2.00       | 227,540,992 | **0**       | 115,624,192 | 3,951,802,112 | **0.663065** | 0.336935 | **0.000000** | 1.000000 | 1.000000 | 0.971573     |

![Effect of FP penalty on TPR/FNR/FPR/TNR](images/fp_penalty_curve.png)

![Merge vs Purge Trade-off](images/merge_vs_purge.png)


### Interpretation

* **fp_penalty = 0.05 → Best coverage** (~98% TPR, ~5% FPR)
* **fp_penalty = 0.2 → Best balance** (~94% TPR, ~2.7% FPR)
* **fp_penalty = 1.0 → Very safe** (TPR ~80%, FPR ~0.5%)
* **fp_penalty = 2.0 → Zero FP mode** (~66% TPR, 0% FPR)

You can choose the mode depending on your routing safety requirements.

---

# Output Format (ocserv)

The final output is written as:

```
no-route = <IP>/<NETMASK>
```

Example:

```
no-route = 1.0.1.0/255.255.255.0
no-route = 1.0.8.0/255.255.248.0
...
```

Both the optimized CHNRoute and the reserved LAN list are appended into `cn_no_route.txt`.

---

# Recommended Settings

For most users:

```
fp_penalty = 0.08
PUBLIC_IP_LINES = 180
```

This yields:

* high CN preservation
* low false positives
* very small no-route list
* stable ocserv behaviour

## Legal Warning (Important)

VPN usage in mainland China may be **restricted, regulated, or illegal** depending on the circumstances and local enforcement.  
This project is provided **for educational and legitimate administrative purposes only**, such as enterprise split-routing, research, or lawful cross-border networking.

**Use responsibly and at your own risk.**  
The author is not responsible for any misuse, legal issues, or consequences arising from the deployment of this tool.

## License
This project is licensed under the MIT License — see the LICENSE file for details.

## Acknowledgement

This project was inspired by the work of **CNMan/ocserv-cn-no-route**, which provides a simplified CHNRoute aggregation for ocserv.  
While that project merges networks into coarse ranges (e.g., /11 or /12), this repository builds on the same core idea but introduces a tunable, FP-aware optimisation model with measurable TPR/FPR behaviour, recursive LAN exclusion, and controlled line-budget aggregation.

Special thanks to CNMan for the original concept and dataset processing approach.

