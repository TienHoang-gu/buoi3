################################################################################
# Automatically-generated file. Do not edit!
# Toolchain: GNU Tools for STM32 (14.3.rel1)
################################################################################

-include ../makefile.init

RM := rm -rf

# All of the sources participating in the build are defined here
-include sources.mk
-include Startup/subdir.mk
-include Src/subdir.mk
-include SDK_1.0.3_NUCLEO-F401RE/shared/Utilities/subdir.mk
-include SDK_1.0.3_NUCLEO-F401RE/shared/Drivers/STM32F401RE_StdPeriph_Driver/src/subdir.mk
-include SDK_1.0.3_NUCLEO-F401RE/shared/Drivers/CMSIS/Source/subdir.mk
-include objects.mk

ifneq ($(MAKECMDGOALS),clean)
ifneq ($(strip $(S_DEPS)),)
-include $(S_DEPS)
endif
ifneq ($(strip $(S_UPPER_DEPS)),)
-include $(S_UPPER_DEPS)
endif
ifneq ($(strip $(C_DEPS)),)
-include $(C_DEPS)
endif
endif

-include ../makefile.defs

OPTIONAL_TOOL_DEPS := \
$(wildcard ../makefile.defs) \
$(wildcard ../makefile.init) \
$(wildcard ../makefile.targets) \


BUILD_ARTIFACT_NAME := bai1_buoi3_gpio_nhom3jetjet
BUILD_ARTIFACT_EXTENSION := elf
BUILD_ARTIFACT_PREFIX :=
BUILD_ARTIFACT := $(BUILD_ARTIFACT_PREFIX)$(BUILD_ARTIFACT_NAME)$(if $(BUILD_ARTIFACT_EXTENSION),.$(BUILD_ARTIFACT_EXTENSION),)

# Add inputs and outputs from these tool invocations to the build variables 
EXECUTABLES += \
bai1_buoi3_gpio_nhom3jetjet.elf \

MAP_FILES += \
bai1_buoi3_gpio_nhom3jetjet.map \

SIZE_OUTPUT += \
default.size.stdout \

OBJDUMP_LIST += \
bai1_buoi3_gpio_nhom3jetjet.list \

OBJCOPY_HEX += \
bai1_buoi3_gpio_nhom3jetjet.hex \


# All Target
all: main-build

# Main-build Target
main-build: bai1_buoi3_gpio_nhom3jetjet.elf secondary-outputs

# Tool invocations
bai1_buoi3_gpio_nhom3jetjet.elf bai1_buoi3_gpio_nhom3jetjet.map: $(OBJS) $(USER_OBJS) C:\Users\Admin\STM32CubeIDE\workspace_2.1.1\pro\ jet\ jet\ 2\bai1_buoi3_gpio_nhom3jetjet\STM32F401RETX_FLASH.ld makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-gcc -o "bai1_buoi3_gpio_nhom3jetjet.elf" @"objects.list" $(USER_OBJS) $(LIBS) -mcpu=cortex-m4 -T"C:\Users\Admin\STM32CubeIDE\workspace_2.1.1\pro jet jet 2\bai1_buoi3_gpio_nhom3jetjet\STM32F401RETX_FLASH.ld" --specs=nosys.specs -Wl,-Map="bai1_buoi3_gpio_nhom3jetjet.map" -Wl,--gc-sections -static -L"D:\SDK_1.0.3_NUCLEO-F401RE\lib_stm" --specs=nano.specs -mfpu=fpv4-sp-d16 -mfloat-abi=hard -mthumb -Wl,--start-group -lc -lm -Wl,--end-group
	@echo 'Finished building target: $@'
	@echo ' '

default.size.stdout: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-size  $(EXECUTABLES)
	@echo 'Finished building: $@'
	@echo ' '

bai1_buoi3_gpio_nhom3jetjet.list: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objdump -h -S $(EXECUTABLES) > "bai1_buoi3_gpio_nhom3jetjet.list"
	@echo 'Finished building: $@'
	@echo ' '

bai1_buoi3_gpio_nhom3jetjet.hex: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objcopy  -O ihex $(EXECUTABLES) "bai1_buoi3_gpio_nhom3jetjet.hex"
	@echo 'Finished building: $@'
	@echo ' '

# Other Targets
clean:
	-$(RM) bai1_buoi3_gpio_nhom3jetjet.elf bai1_buoi3_gpio_nhom3jetjet.hex bai1_buoi3_gpio_nhom3jetjet.list bai1_buoi3_gpio_nhom3jetjet.map default.size.stdout
	-@echo ' '

secondary-outputs: $(SIZE_OUTPUT) $(OBJDUMP_LIST) $(OBJCOPY_HEX)

fail-specified-linker-script-missing:
	@echo 'Error: Cannot find the specified linker script. Check the linker settings in the build configuration.'
	@exit 2

warn-no-linker-script-specified:
	@echo 'Warning: No linker script specified. Check the linker settings in the build configuration.'

.PHONY: all clean dependents main-build fail-specified-linker-script-missing warn-no-linker-script-specified

-include ../makefile.targets
