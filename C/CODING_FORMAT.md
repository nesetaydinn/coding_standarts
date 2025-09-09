# CODING FORMAT RULES

First, I prepared a template for Eclipse-based IDEs. You can [download it here](../coding_profile.xml) and add it to your IDE.

`Window` -> `Preferences` -> `C/C++` -> `Code Style` -> `Formatter` -> `Import`

## INDENTATIONS

Indentation should use `2` spaces because `4` or `8` spaces are too long and cause excessive shifting of code blocks. Also, add `1` space between all elements within lines.

Example;
```C
uint8_t ChecksumCalculator(uint8_t *arr, uint16_t len)
{
  uint32_t _sum = 0;

  for (uint16_t c = 0; c < len; c++)
    _sum += arr[c];

  return (_sum & 0xFF);
}
```


## MARGIN COLUMN

The margin should be `120` characters and the margin limit should be enabled. Why? Because the 80-character limit is too short.

`Window` -> `Preferences` -> `General` -> `Editors` -> `Text Editors` -> `Show Print Margin`


## BRACKETS

- We never use K&R style for scoping brackets, only use Allman style.

❌ K&R style - Never use it
```C
void foo () {
if (true) {

  } else {

  }
}
```

✅ Allman style
```C
void foo ()
{
  if (true)
  {

  }
  else
  {

  }
}
```

## OTHER RULES

### BLANK LINE USAGE

- Add a blank line between all scopes outside of methods.

❌ Don't do this
```C
#include "stdint.h"
uint8_t a;
void foo ()
{
}
void loo ()
{
}
```

✅ This is better for reader
```C
#include "stdint.h"

uint8_t a;

void foo ()
{
}

void loo ()
{
}

```

### END OF FILE (EOF)

- Don't forget `EOF`. Add a blank line at the end of the file.

```C
void loo ()
{
}
// <-- There should be a blank line here (EOF)
```

### MACRO ALIGNMENT

- Don't use single spacing for comments or values in macros - align them properly.

❌ This form is not good:
```C
#define COMM_RX_TO 10 // Receive timeout, uint: mSec
#define COMM_TX_TO 5 // Receive timeout, uint: mSec
#define COMM_RX_ARR_SIZE 128 // Receiver buffer array size  
```

✅ This form is better:
```C
#define COMM_RX_TO        10 // Receive timeout, uint: mSec
#define COMM_TX_TO         5 // Receive timeout, uint: mSec
#define COMM_RX_ARR_SIZE 128 // Receiver buffer array size  
```

### VARIABLE NAMING

❌ Bad naming
```C
uint8_t a;
int x;
int tmp;
```

✅ Good naming
```C
uint8_t checksum_value;
int sensor_read_count;
```

### VARIABLE TYPES

- Only use `stdint.h` library types for integer values. Never use custom stupid forms u8, i16. And use the boolean variables via `stdbool.h`

❌ Bad variable types
```C
i16_t int_value_;
u8_t bool_value_;
```

✅ Standart variable types
```C
int16_t int_value_;
bool bool_value_;
```

### HEADER GUARD

❌ Missing guard
```C
#ifndef MY_HEADER_H
#define MY_HEADER_H

// code

#endif
```

❌ Proper guard
```C
#ifndef MY_HEADER_H_
#define MY_HEADER_H_

// code

#endif // MY_HEADER_H_
```

### INCLUDE ORDER

Recommended order:
1. System libraries
2. Third-party libraries
3. Local header files

Example:
```C
#include <stdio.h>
#include <stdint.h>

#include "external_lib.h"

#include "my_header.h"
#include "config.h"
```

### VARIABLE CREATING

- Newer create the variables without starting value, it can get the garbage value.

❌ Never do
```C
void foo(void)
{
  uint8_t _try_cnt; // The value gets a garbage value by RAM, example 117

  while (++_try_cnt < 5) // The loop doesn't work
  {
      // ...
  }
}
```

✅ Rigth form
```C
void foo(void)
{
  uint8_t _try_cnt = 0;

  while (++_try_cnt < 5)
  {
      // ...
  }
}
```

- And sometimes, developers declare the variables in same line. These are not readable.

❌ Bad for reader
```C
uint32_t tick_cnt_, tick_limit_;
```

✅ Better than other
```C
uint32_t tick_cnt_;
uint32_t tick_limit_;
```

### FUNCTION LENGTH AND COMPLEXITY
- Functions should generally not exceed 50 lines
- Split complex functions into smaller, focused functions
- Maximum cyclomatic complexity: 10

❌ Bad for following the code
```C
float InsuranceCalculatePremium(uint8_t age, uint8_t driving_experience, uint8_t accidents, 
  bool has_diabetes, bool has_heart_disease, bool is_smoker, int car_age, int engine_size)
{
  float _base_premium = 1000.0f;
  float _premium = _base_premium;

  if (age < 25)
  {
    _premium *= 1.5f;
    if (age < 21)
    {
      _premium *= 1.2f;
    }
  }
  else if (age > 65)
  {
    _premium *= 1.3f;
    if (age > 75)
    {
      _premium *= 1.4f;
    }
  }

  if (driving_experience < 2)
  {
    _premium *= 1.6f;
  }
  else if (driving_experience < 5)
  {
    _premium *= 1.3f;
  }
  else if (driving_experience > 20)
  {
    _premium *= 0.9f;
  }

  if (accidents > 0)
  {
    if (accidents == 1)
    {
      _premium *= 1.2f;
    }
    else if (accidents == 2)
    {
      _premium *= 1.5f;
    }
    else
    {
      _premium *= 2.0f;
    }
  }

  if (has_diabetes)
  {
    _premium *= 1.2f;
    if (age > 60)
    {
      _premium *= 1.1f;
    }
  }

  if (has_heart_disease)
  {
    _premium *= 1.4f;
  }

  if (is_smoker)
  {
    _premium *= 1.3f;
    if (age < 40)
    {
      _premium *= 1.1f;
    }
  }

  if (car_age > 10)
  {
    _premium *= 1.2f;
  }
  else if (car_age > 5)
  {
    _premium *= 1.1f;
  }

  if (engine_size > 2000)
  {
    _premium *= 1.3f;
  }
  else if (engine_size > 1600)
  {
    _premium *= 1.15f;
  }

  if (_premium > 5000.0f)
  {
    _premium = 5000.0f;
  }
  else if (_premium < 500.0f)
  {
    _premium = 500.0f;
  }

  return _premium;
}
```

✅ Refactored code easy readable
```C
static float CalculateAgeFactor(uint8_t age)
{
  if (age < 21)
    return 1.8f;
  if (age < 25)
    return 1.5f;
  if (age > 75)
    return 1.82f;
  if (age > 65)
    return 1.3f;
  return 1.0f;
}

static float CalculateExperienceFactor(uint8_t driving_experience)
{
  if (driving_experience < 2)
    return 1.6f;
  if (driving_experience < 5)
    return 1.3f;
  if (driving_experience > 20)
    return 0.9f;
  return 1.0f;
}

static float CalculateAccidentFactor(uint8_t accidents)
{
  switch (accidents)
  {
    case 0:
      return 1.0f;

    case 1:
      return 1.2f;

    case 2:
      return 1.5f;

    default:
      return 2.0f;
  }
}

static float CalculateHealthFactor(uint8_t age, bool has_diabetes, 
  bool has_heart_disease, bool is_smoker)
{
  float _factor = 1.0f;

  if (has_diabetes)
  {
    _factor *= 1.2f;
    if (age > 60) _factor *= 1.1f;
  }

  if (has_heart_disease)
  {
    _factor *= 1.4f;
  }

  if (is_smoker)
  {
    _factor *= 1.3f;
    if (age < 40) _factor *= 1.1f;
  }

  return _factor;
}

static float CalculateVehicleFactor(int car_age, int engine_size)
{
  float _factor = 1.0f;

  if (car_age > 10)
  {
    _factor *= 1.2f;
  }
  else if (car_age > 5)
  {
    _factor *= 1.1f;
  }

  if (engine_size > 2000)
  {
    _factor *= 1.3f;
  }
  else if (engine_size > 1600)
  {
    _factor *= 1.15f;
  }

  return _factor;
}

static float ApplyPremiumLimits(float premium)
{
  const float MAX_PREMIUM = 5000.0f;
  const float MIN_PREMIUM = 500.0f;

  if (premium > MAX_PREMIUM) return MAX_PREMIUM;
  if (premium < MIN_PREMIUM) return MIN_PREMIUM;
  return premium;
}

float InsuranceCalculatePremium(uint8_t age, uint8_t driving_experience, 
  uint8_t accidents, bool has_diabetes, bool has_heart_disease, bool is_smoker, 
  int car_age, int engine_size)
{
  const float _base_premium = 1000.0f;

  float _premium = _base_premium;
  _premium *= calculate_age_factor(age);
  _premium *= calculate_experience_factor(driving_experience);
  _premium *= calculate_accident_factor(accidents);
  _premium *= calculate_health_factor(age, has_diabetes, has_heart_disease, is_smoker);
  _premium *= calculate_vehicle_factor(car_age, engine_size);

  return apply_premium_limits(_premium);
}
```

Go to [Code structure and organization part](CODE_STRUCTURE_AND_ORGANIZATION.md)
