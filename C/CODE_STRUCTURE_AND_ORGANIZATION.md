# CODE STRUCTURE AND ORGANIZATION

## HEADER FILE STRUCTURE

- The header file contains respectively guard head, includes, macros, enums, structs, methods and guard tail. 

```C
#ifndef MY_MODULE_H_
#define MY_MODULE_H_

/* INCLUDEs */
#include <stdint.h>
#include <stdbool.h>

#include "common_types.h"

/* MACROs */
#define MY_MODULE_MAX_DATA_SIZE  256
#define MY_MODULE_MIN_DATA_SIZE  16
#define MY_MODULE_NAME_DATA_SIZE 32

/* ENUMs */
typedef enum
{
  _MY_MODULE_OP_MODE_IDLE    = 0,
  _MY_MODULE_OP_MODE_ACTIVE  = 1,
  _MY_MODULE_OP_MODE_STANDBY = 2,
  _MY_MODULE_OP_MODE_ERROR   = 3,
  _MY_MODULE_OP_MODE_COUNT   = 4
} my_module_op_mode_e;

/* STRUCTs */
typedef struct
{
  uint32_t id;
  char name[MY_MODULE_NAME_DATA_SIZE];
#if DEBUG
  my_module_op_mode_e mode;
#else
  uint8_t mode;
#endif
    uint16_t data_length;
    uint8_t data_buffer[MY_MODULE_MAX_DATA_SIZE];
} my_module_data_t;

/* METHODs */
bool my_module_Init(void);

#endif // MODULE_NAME_H_
```

## SOURCE FILE STRUCTURE

- Source files contain respectively includes (first module's header file) and `extern` variables. And other module variables. And static methods prototypes. And methods bodies (First init method, and last deinit method (if available)).

```C
/* INCLUDES */
#include "my_module.h"

/* VARIABLES */
extern uint32_t global_counter_ = 0;
static bool module_initialized_ = false;
static float internal_data_[10];

/* METHOD PROTOTYPES */
static void my_module_InternalProcessData(void);
static bool my_module_ValidateParameters(int8_t param);
static void my_module_CleanupResources(void);

/* METHOD BODIES */

bool my_module_Init(void)
{
  if (module_initialized_)
    return false;
    
  for (int i = 0; i < 10; i++)
    internal_data_[i] = 0.0f;
    
  module_initialized_ = true;
  return true;
}

void my_module_InternalProcessData(void)
{
  for (int i = 0; i < 10; i++)
    internal_data_[i] += global_counter_ * 0.1f;
}

bool my_module_ValidateParameters(int32_t param)
{
  return ((param >= 0) && (param < 10));
}

void my_module_Process(int parameter)
{
  if (!module_initialized_)
    return;
    
  if (!my_module_ValidateParameters(parameter))
    return;
    
  my_module_InternalProcessData();
}

void my_module_CleanupResources(void)
{
  printf("Cleaning up module resources\n");
}

void my_module_DeInit(void)
{
  if (!module_initialized_)
    return;
    
  my_module_CleanupResources();
  module_initialized_ = false;
}
```

Go to [Documentation part](DOCUMENTATION_RULES.md)
