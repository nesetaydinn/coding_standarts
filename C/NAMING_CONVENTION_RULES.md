# NAMING CONVENTION RULES

## VARIABLES

- `Global variables`: `snake_case` + `_`
- `Local variables`: `_` + `snake_case`
- `Formal variables`: `snake_case`

### Example

- Global variable example:
```C
uint32_t flags_;
```

- Local variable example:
```C
void common_Swap(uint32_t *val_1, uint32_t *val_2)
{
  uint32_t _buff = *val_1;
  *val_1 = *val_2;
  *val_2 = _buff;
}

```
- Formal variable example:
```C
bool common_IsFlagSet(uint32_t flags, uint32_t flag_mask);
```

## MACROS

<MODULE_NAME>: Header file as `CONSTANT_CASE` in macro defines.

- `Include guard define `: <MODULE_NAME> + `_H_`
- `Macros define`: <MODULE_NAME> + `CONSTANT_CASE`

### Example

- header file name is my_obj.h:
```C
#ifndef MY_OBJ_H_
#define MY_OBJ_H_

/* MACROs */
#define MY_OBJ_EXAMPLE_INT 0x1000
#define MY_OBJ_EXAMPLE_STR "STRING"

#endif // MY_OBJ_H_
```

## ENUMS

<enum_name>: `lib_name_` + `snake_case` for enum type name.

<ENUM_NAME>: `CONSTANT_CASE` for enum elements.

- `Enums type names`: <enum_name> + `_e`
- `Enums element names`: `_` + <ENUM_NAME> + `CONSTANT_CASE`

### Example

```C
#ifndef MY_OBJ_H_
#define MY_OBJ_H_

/* ENUMs */
typedef enum
{
  _MY_OBJ_ENUM_ELEMENT_0 = 0x00,
  _MY_OBJ_ENUM_ELEMENT_1 = 0x01
} my_obj_enum_e;

#endif // MY_OBJ_H_
```

## STRUCTS

<struct_name>: `snake_case` for struct type name.

- `Structs type names`: <struct_name> + `_t`
- `Structs element names`: `snake_case`

```C
#ifndef MY_OBJ_H_
#define MY_OBJ_H_

/* STRUCTs */
typedef struct
{
  uint8_t element;
} my_obj_struct_t;

#endif // MY_OBJ_H_
```

Why do we prefer the Allman style? Because `the scope following is easy`.

## METHODS

- The function or method names should be `PascalCase` but all library methods gets gets library name as `snake_case`.

- Library Method example
```C
#ifndef MY_OBJ_H_
#define MY_OBJ_H_

/* METHODs */

void my_obj_SetValue(...);

void my_obj_GetValue(...);

#endif // MY_OBJ_H_
```

- When you define a method in main files. main.c or main.h you only use `PascalCase`.

- main.c
```C
// ...

static void Uart4Init(...);

bool SetVTOR(...);

void main()
{
  // ...
}

// ...
```

- Generally, i prefer creating a common library file for common methods.

```C
#ifndef COMMON_H_
#define COMMON_H_

/* METHODs */

float common_MapFloat(...);

int32_t common_MapInt32(...);

#endif // COMMON_H_
```

## FILES

- File names should be `snake_case` format. And the IC driver files have a suffix `_drv`.

Examples;

- `st7789_drv.h`
- `comm_manager.h`
- `kalman_filter.h`

Go to [Coding format](CODING_FORMAT.md)
