# Formula Engine

## Overview

The Formula Engine is responsible for calculating tailoring formulas based on measurements.

## Features

- Support for basic mathematical operations
- Variable substitution
- Formula templates
- Custom formula definitions

## Formula Syntax

Formulas can include variables in the format `{variable_name}`.

### Example
```
chest_width = {chest} * 0.5
sleeve_length = {length} - {shoulder}
```

## Implementation

The formula engine processes JSON configuration files to apply calculations to measurements.