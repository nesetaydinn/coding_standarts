
# DOCUMENTATION RULES

## DOXYGENS

- Write doxygens for all methods.

```C
/**
 * @brief Processes the provided data buffer.
 * This function takes a pointer to a data buffer and its length, then performs
 * the necessary processing operations on the data. The specific processing
 * details depend on the implementation.
 * @param data   Pointer to the data buffer to be processed. Must not be NULL
 *                   if length > 0. The data buffer should remain valid for the
 *                   duration of the function call.
 * @param length Length of the data buffer in bytes. Must be 0 if data is NULL.
 * 
 * @return error_code_t Returns an error code indicating the result of the processing:
 *         - ERROR_SUCCESS if processing completed successfully
 *         - ERROR_INVALID_PARAMETER if invalid parameters are provided
 *         - ERROR_PROCESSING_FAILED if data processing failed
 *         - Other implementation-specific error codes
 */
error_code_t ProcessData(const uint8_t* data, uint16_t length)
{
  // Function implementation
}
```

## FLOWCHARTS

- Use mermaid for all state machines. And libraries.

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

```mermaid
flowchart TD
  Start[Insurance Premium Calculation] --> Base[Start with Base Premium: $1000]
  Base --> AgeCalc[Calculate Age Factor]

  AgeCalc --> AgeCheck1{age < 21?}
  AgeCheck1 -->|Yes| AgeResult1[Return 1.8]
  AgeCheck1 -->|No| AgeCheck2{age < 25?}
  AgeCheck2 -->|Yes| AgeResult2[Return 1.5]
  AgeCheck2 -->|No| AgeCheck3{age > 75?}
  AgeCheck3 -->|Yes| AgeResult3[Return 1.82]
  AgeCheck3 -->|No| AgeCheck4{age > 65?}
  AgeCheck4 -->|Yes| AgeResult4[Return 1.3]
  AgeCheck4 -->|No| AgeResult5[Return 1.0]

  Base --> ExpCalc[Calculate Experience Factor]

  ExpCalc --> ExpCheck1{driving_experience < 2?}
  ExpCheck1 -->|Yes| ExpResult1[Return 1.6]
  ExpCheck1 -->|No| ExpCheck2{driving_experience < 5?}
  ExpCheck2 -->|Yes| ExpResult2[Return 1.3]
  ExpCheck2 -->|No| ExpCheck3{driving_experience > 20?}
  ExpCheck3 -->|Yes| ExpResult3[Return 0.9]
  ExpCheck3 -->|No| ExpResult4[Return 1.0]

  Base --> AccidentCalc[Calculate Accident Factor]

  AccidentSwitch -->|0| AccidentResult1[Return 1.0]
  AccidentSwitch -->|1| AccidentResult2[Return 1.2]
  AccidentSwitch -->|2| AccidentResult3[Return 1.5]
  AccidentSwitch -->|Default| AccidentResult4[Return 2.0]

  Base --> HealthCalc[Calculate Health Factor]

  HealthCalc --> InitHealth[Initialize factor = 1.0]
  InitHealth --> DiabetesCheck{has_diabetes?}
  DiabetesCheck -->|Yes| DiabetesMultiply[Multiply by 1.2]
  DiabetesCheck -->|No| HeartCheck
  DiabetesMultiply --> DiabetesAgeCheck{age > 60?}
  DiabetesAgeCheck -->|Yes| DiabetesAgeMultiply[Multiply by 1.1]
  DiabetesAgeCheck -->|No| HeartCheck
  DiabetesAgeMultiply --> HeartCheck

  HeartCheck{has_heart_disease?} -->|Yes| HeartMultiply[Multiply by 1.4]
  HeartCheck -->|No| SmokerCheck
  HeartMultiply --> SmokerCheck

  SmokerCheck{is_smoker?} -->|Yes| SmokerMultiply[Multiply by 1.3]
  SmokerCheck -->|No| ReturnHealth[Return factor]
  SmokerMultiply --> SmokerAgeCheck{age < 40?}
  SmokerAgeCheck -->|Yes| SmokerAgeMultiply[Multiply by 1.1]
  SmokerAgeCheck -->|No| ReturnHealth
  SmokerAgeMultiply --> ReturnHealth

  Base --> VehicleCalc[Calculate Vehicle Factor]

  VehicleCalc --> InitVehicle[Initialize factor = 1.0]
  InitVehicle --> CarAgeCheck1{car_age > 10?}
  CarAgeCheck1 -->|Yes| CarAgeMultiply1[Multiply by 1.2]
  CarAgeCheck1 -->|No| CarAgeCheck2{car_age > 5?}
  CarAgeCheck2 -->|Yes| CarAgeMultiply2[Multiply by 1.1]
  CarAgeCheck2 -->|No| EngineCheck1
  CarAgeMultiply1 --> EngineCheck1
  CarAgeMultiply2 --> EngineCheck1

  EngineCheck1{engine_size > 2000?} -->|Yes| EngineMultiply1[Multiply by 1.3]
  EngineCheck1 -->|No| EngineCheck2{engine_size > 1600?}
  EngineCheck2 -->|Yes| EngineMultiply2[Multiply by 1.15]
  EngineCheck2 -->|No| ReturnVehicle[Return factor]
  EngineMultiply1 --> ReturnVehicle
  EngineMultiply2 --> ReturnVehicle

  Base --> MultiplyAll[Multiply base premium by all factors]
  MultiplyAll --> ApplyLimits[Apply Premium Limits]

  ApplyLimits --> MaxCheck{premium > 5000?}
  MaxCheck -->|Yes| ReturnMax[Return 5000]
  MaxCheck -->|No| MinCheck{premium < 500?}
  MinCheck -->|Yes| ReturnMin[Return 500]
  MinCheck -->|No| ReturnFinal[Return calculated premium]

  ReturnFinal --> End[End - Return Final Premium]
```

Go to [Version control part](VERSION_CONTROL.md)
