# OVERVIEW

## 🚀 Vision and Mission

This document has been prepared to promote engineering excellence in the embedded software ecosystem and to establish a sustainable software development culture. It aims to ensure that every piece of code produced by your team meets industry standards, is future-proof, and maintains professional quality.

## 📊 Current State Analysis
Critical issues identified during code reviews:

    ❌ Lack of standards: Inconsistent coding styles

    ❌ Architectural gaps: Absence of systematic approach

    ❌ Readability crisis: Complex and hard-to-understand code structures

    ❌ Maintenance difficulty: Time-consuming problem solving

## 🎯 Expected Transformation After Implementation

The transformation you will achieve by adopting this standard:

| Before                         | After                                 |
|--------------------------------|---------------------------------------|
| Complex, incomprehensible code | Elegant, readable, and aesthetic code |
| Debugging nightmare            | Easy error detection and tracing      |
| Accumulating technical debt    | Sustainable codebase                  |
| Team incompatibility           | Seamless team collaboration           |
| New feature resistance         | Flexible and extensible architecture  |

## Examples

> A shitcode example;
```C

u32_t* shutdown_reason;
u32_t state_buff;
bool acilisPinDurumu;

void checkForShutdownRequests()
{
    bool sarjEdiliyorMu=is_charging_sys;
    uint32_t* kapanmaNedeni=shutdown_reason;
    
    static bool buttonPressed=false;
    static uint32_t baslama_zamani=0;
    
    // Eger sistem aciliyor veya sadece sarj modunda degilse
    if(!(state_buff == 1 || state_buff == 2)){
        if(acilisPinDurumu){
            if(HAL_GPIO_ReadPin(GUC_DUGMESI_PORT, GUC_DUGMESI_PIN) != GPIO_PIN_RESET) {last_open_pin_state=false;}
            return;
        }
        
        if (buttonPressed) {
            if(HAL_GPIO_ReadPin(GUC_DUGMESI_PORT, GUC_DUGMESI_PIN) == GPIO_PIN_RESET){
                if (xTaskGetTickCount() > (baslama_zamani + KAPANMA_SURESI)) 
                {
                    HAL_TIM_PWM_Stop(&htim2, TIM_CHANNEL_4);
                    
                    HAL_GPIO_WritePin(SHUTDOWN_PORT, SHUTDOWN_PIN, GPIO_PIN_SET);
                    
                    if (sarjEdiliyorMu) { *kapanmaNedeni = 0x19252200 | 0x01; NVIC_SystemReset(); }
                }
            } 
            else { buttonPressed = false; baslama_zamani = 0; }
        } 
        else if (HAL_GPIO_ReadPin(GUC_DUGMESI_PORT, GUC_DUGMESI_PIN) == GPIO_PIN_RESET) 
        {
            buttonPressed = true;
            baslama_zamani = xTaskGetTickCount();
        }
    } 
    else if (state_buff == 1 && !sarjEdiliyorMu) 
    {
        HAL_TIM_PWM_Stop(&htim2, TIM_CHANNEL_4);
        HAL_GPIO_WritePin(SISTEM_KAPATMA_PORT, SISTEM_KAPATMA_PIN, GPIO_PIN_SET);
    }
}

bool opening_status_checker();

```

WTF! This has to be realistic best examples of badly written state checking code. No one would ever want to maintain this. For example, what is the meaning of the address `0x19252200`? And What is `1 and 2`? What is even happening here?

Honestly, my usual approach would be to never waste time trying to understand code like this; I would just rewrite it from scratch. But let's try to understand this terrible code anyway.

First, the `opening_status_checker()` and `checkForShutdownRequests()` functions naming conventions are differently, why? And the magic numbers are writing to the spesific `kapanmaNedeni` memory addresses. But what is the meaning of the value, and why are these specific values being written? So how can I check the value?

And the other issues; the cases don't isolated so the code is crowded. Another one, why do you use differently langueges in the code? And other things.

The code is completely unreadable and lacks any form of documentation. Below, we will provide a clean code example to show how it should be done.

> An clean code example for same goal;

> pwr_cntrl.h
```C
#ifndef _PWR_CNTRL_H_
#define _PWR_CNTRL_H_

#include "main.h"
#include "stdbool.h"
#include "stdint.h"

/* MACROs */

#define PWR_CNTRL_MEM_MAGIC_KEY         0x19252200 // Memory magic number for garbage or real value checking
#define PWR_CNTRL_DEV_CLOSING_ON_CHARGE 0x01
#define PWR_CNTRL_CLOSING_BTN_THRESHOLD 1000 // mSec

/* ENUMs */

typedef enum
{
  _PWR_CNTRL_SYS_STATE_UNKNOWN       = 0x00,
  _PWR_CNTRL_SYS_STATE_CHARGING_ONLY = 0x01,
  _PWR_CNTRL_SYS_STATE_BOOTING       = 0x02,
  // ...
} pwr_cntrl_sys_state_e;

/* STRUCTs */

typdefe struct
{
  uint8_t state;
  bool is_system_ready_for_shutdown;
  bool is_btn_pressed;
  uint32_t btn_press_start_time;
  bool is_dev_charging;
  // ...
} pwr_cntrl_status_t;

typdefe struct
{
  // ...
  pwr_cntrl_status_t status;
  // ...
} pwr_cntrl_t;

/* METHODs */

/**
 * @brief Power controller handle initialize parameter and creator.
 * @param self Address of the power controller object
 * @return When the initialize opeartion successful true, else false
*/
bool pwr_cntrl_Init(pwr_cntrl_t *self);

/**
 * @brief Checks for and processes system shutdown requests.
 * @param self Address of the power controller object
*/
void pwr_cntrl_CheckClosingRequests(pwr_cntrl_t *self);

/**
 * @brief Checks for and processes system power-on requests.
 * @param self Address of the power controller object
*/
void pwr_cntrl_CheckOpeningRequests(pwr_cntrl_t *self);

#endif // _PWR_CNTRL_H_
```

> pwr_cntrl.c
```C
#include "pwr_cntrl.h"

/* COMMON VARIABLEs */
// It's part of shared memory for giving the closing reason information to bootloader or etc. 
extern uint32_t *shared_mem_shutdown_reason;

/* PRIVATE METHODs */

/**
 * @brief Close the power of device.
 * @param self Address of the power controller object
*/
static void pwr_cntrl_ClosePower(pwr_cntrl_t *self);

/**
 * @brief Power button pressing state.
 * @return When the button pressed returns true
*/
static bool pwr_cntrl_IsPowerButtonPressed();

bool pwr_cntrl_Init(pwr_cntrl_t *self)
{
  if (NULL == self)
    return;
  // ...
  self->status.is_system_ready_for_shutdown = !pwr_cntrl_IsPowerButtonPressed();
}

void pwr_cntrl_CheckClosingRequests(pwr_cntrl_t *self)
{
  if (_PWR_CNTRL_SYS_STATE_BOOTING == self->status.state)
    return;

  if (!self->status.is_system_ready_for_shutdown)
  {
    if (pwr_cntrl_IsPowerButtonPressed())
      return;
    self->status.is_system_ready_for_shutdown = true;
  }

  if ((_PWR_CNTRL_SYS_STATE_CHARGING_ONLY == self->status.state) &&
    !self->status.is_dev_charging)
  {
    pwr_cntrl_ClosePower(self);
    return;
  }

  if (!self->status.is_btn_pressed)
  {
    if (pwr_cntrl_IsPowerButtonPressed())
    {
      self->status.is_btn_pressed = true;
      self->status.btn_press_start_time = xTaskGetTickCount();
      return;
    }
    return;
  }

  if (pwr_cntrl_IsPowerButtonPressed())
  {
    if (xTaskGetTickCount() > (self->status.btn_press_start_time + PWR_CNTRL_CLOSING_BTN_THRESHOLD))
    {
      pwr_cntrl_ClosePower(self);
    }
    return;
  }

  self->status.is_btn_pressed = false;
  self->status.btn_press_start_time = 0;
}

void pwr_cntrl_CheckOpeningRequests(pwr_cntrl_t *self)
{
  // ...
}

void pwr_cntrl_ClosePower(pwr_cntrl_t *self)
{
  HAL_TIM_PWM_Stop(&htim2, TIM_CHANNEL_4); // Screen backligth PWM close
  HAL_GPIO_WritePin(SYS_SHUTDOWN_GPIO_Port, SYS_SHUTDOWN_Pin, GPIO_PIN_SET);
  if (self->status.is_dev_charging)
  {
    *shared_mem_shutdown_reason = PWR_CNTRL_MEM_MAGIC_KEY | 
      PWR_CNTRL_DEV_CLOSING_ON_CHARGE;
    NVIC_SystemReset(); // Reboot MCU when the MCU feeds by charger
  }
}

bool pwr_cntrl_IsPowerButtonPressed(void)
{
  // The pin connected pull-up hence when the button pressed pin goes to low side
  return (GPIO_PIN_RESET == HAL_GPIO_ReadPin(OK_POWER_BUTTON_GPIO_Port, OK_POWER_BUTTON_Pin));
}

```

Now, Through this comprehensive refactoring process, we have achieved numerous significant improvements beyond the initial cleanup. The code now features a consistent naming convention with all variables and functions standardized in English, eliminating the previous language mixing. We've implemented robust type safety through enumerations and defensive programming practices with null pointer validation. The modular architecture encapsulates all related data within the pwr_cntrl_t structure, providing proper isolation and eliminating global state variables. Readability has been dramatically enhanced through function decomposition into smaller, focused methods with single responsibilities, while comprehensive Doxygen documentation explains both the "what" and "why" of each operation. The solution now includes proper error handling, clear debugging capabilities through well-defined state enums, and improved platform independence through hardware abstraction. We've eliminated static variables in favor of instance-based state management, removed code duplication by centralizing common operations, and significantly improved testability through reduced dependencies and predictable function behavior. This transformation not only makes the code functional but also maintainable, extensible, and ready for future development.

Perhaps, some people say this is an over-engineering or over-abstraction. But it's not right here. Because, We don't talk about a basic blinking project. Really, if you use these patterns for only led blinking, then it can be over-enginerring. But, we usually work on complex project with a team. Hence we should apply the design patterns and we clean coding rules.

# DOCUMENTATION MAP

[Code structure and organization](C/CODE_STRUCTURE_AND_ORGANIZATION.md) and [Coding format](C/CODING_FORMAT.md) and [Documentation rules](C/DOCUMENTATION_RULES.md) and [Naming convention](C/NAMING_CONVENTION_RULES.md) files contain the readable code rules via object pattern. And the [Design patterns](C/DESIGN_PATTERNS.md) file contain the smart coding patterns. And the [Version control](C/VERSION_CONTROL.md) file contains the versioning the firmwares.

Please, firstly read the design patterns and after create an example project. And read the readable code rules. And examine the code examples. And try it in your project.

> You can give me feedback on [my mail address](mailto:nesetaydin@gmail.com) for improvment the rules. 

Best regards...
