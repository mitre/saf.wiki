### Compliance Validation

Validation of compliance from results sets is achieved through the `saf validate:threshold` command using values defined in a YAML file, which can be generated using ``saf generate:threshold``

For example, to generate a threshold YAML file based off of a known-good results set:

``saf generate:threshold --input ./path/to/your/hdf/file.json --output thresholds.yml``


And then to validate the compliance of a file:

``saf validate:threshold --templateFile ./thresholds.yml --input ./path/to/some/other/hdf/file.json``


---

### Templates

Note: Total Minimums/Maximums are available as of version 1.1.10.

Minimum 80% compliance, minimum of 10 passed controls, maximum of 2 failed controls
```yaml
compliance:
  min: 80
passed:
  total:
    min: 18
failed:
  total:
    max: 2
```

Minimum 95% compliance, no critical or high failed controls, no errors, and no skipped controls:

```yaml
compliance:
  min: 95
failed:
  critical:
    max: 0
  high:
    max: 0
skipped:
  total:
    max: 0
error:
  total:
    max: 0
```

Compliance and controls should have exact counts:

```yaml
compliance:
  min: 83
  max: 83
passed:
  critical:
    min: 0
    max: 0
  high:
    min: 19
    max: 19
  medium:
    min: 159
    max: 159
  low:
    min: 8
    max: 8
failed:
  critical:
    min: 0
    max: 0
  high:
    min: 3
    max: 3
  medium:
    min: 18
    max: 18
  low:
    min: 6
    max: 6
skipped:
  critical:
    min: 0
    max: 0
  high:
    min: 2
    max: 2
  medium:
    min: 7
    max: 7
  low:
    min: 0
    max: 0
error:
  critical:
    min: 0
    max: 0
  high:
    min: 0
    max: 0
  medium:
    min: 1
    max: 1
  low:
    min: 0
    max: 0
no_impact:
  none:
    min: 24
    max: 24
```