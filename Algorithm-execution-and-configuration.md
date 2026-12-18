This page documents the generic way that Desbordante provides to configure and execute an algorithm. This page is mostly meant for developers, but the first part of it is useful for users.

# Typical Python usage

The steps to run an algorithm in Python are:
1. Create the algorithm's object
2. Call its `load_data` method with the appropriate parameters
3. Call its `execute` method with the appropriate parameters
4. Get the results
```py
algo = desbordante.task.algorithms.Algo()
algo.load_data(param_l1=value_l1, param_l4=value_l4)
algo.execute(param_e1=value_e1, param_e2=value_e2, param_e6=value_e6)
for pattern in algo.get_patterns():
    ...
```

The parameters an algorithm needs are listed in its class's help page:
```py
>>> help(desb.mfd_verification.algorithms.MetricVerifier)
```
```
Help on class MetricVerifier in module desbordante.mfd_verification.algorithms:

class MetricVerifier(desbordante.Algorithm)
 |  Options:
 |  table: table processed by the algorithm
 |  is_null_equal_null: specify whether two NULLs should be considered equal
 |  lhs_indices: LHS column indices
 |  metric_algorithm: MFD algorithm to use
 |  [brute|approx|calipers]
 |  dist_from_null_is_infinity: specify whether distance from NULL value is infinity (if not, it is 0)
 |  parameter: metric FD parameter
 |  q: q-gram length for cosine metric
 |  rhs_indices: RHS column indices
 |  metric: metric to use
 |  [euclidean|levenshtein|cosine]
```

Currently, unused parameters are ignored, so you can pass all of them to both stages if you don't know which one belongs where. In the future, you may be given warnings when a parameter is not used.

---

> [!NOTE]
> There is a long-standing terminology error in the project, where algorithm parameters are called "options". If you see "Option" in internal code, it refers to an algorithm parameter.

# Generic algorithm usage sequence

Desbordante provides a generic way to compute a result from the input data and some parameters by defining instances of the `Algorithm` class. To comply with its interface, each algorithm's operations are divided into two stages: preprocessing and execution. The preprocessing stage begins on a `LoadData` call, and the execution stage begins on an `Execute` call. The algorithm's object must be provided with the appropriate parameters before each stage is started.

The `LoadData` method checks that the preprocessing stage configuration has been completed, calls `LoadDataInternal`, then starts the execution stage configuration. The `LoadDataInternal` method is supposed to be overloaded by the algorithm classes to have the preprocessing code inside it. There aren't clear definitions to what that is exactly currently, but generally it's expected to load the data from the outside (CSV file, DataFrame) into the data structures the algorithm's implementation can use and stop.

The `Execute` method checks that the execution stage configuration has been completed, calls `ResetState` and `ExecuteInternal` (both should be overloaded by the algorithm's class), then resets *the configuration* back to the state immediately after `LoadData` has finished. `ResetState` is supposed to reset the algorithm object's internal state such that `Execute` can be called many times over on it and return the same results when called with the same parameters (excluding randomness effects, if relevant). `ExecuteInternal` is supposed to contain the substantive code of the algorithm that computes the result by using the data structures created by the preprocessing code.

The results are supposed to be retrievable with a method call after `Execute` has finished successfully. `ResetState` is called before `ExecuteInternal` instead of after so that the fields containing the result are not reset after having been computed.

# Configuration mechanism

Configuration for an algorithm stage is performed by setting the stage's parameters. Internally, parameters are set one-by-one, which is hidden away in the Python code. Once a value has been set, more parameters may need to be set. The configuration for a stage is considered finished once there are no parameters that need to be set left.

## Using the configuration system

The `Algorithm` class provides these public methods related to algorithm parameters:
* `SetOption(name, value)`
* `GetNeededOptions()`
* `GetTypeIndex(name)`
* `GetPossibleOptions()`
* `GetDescription(name)`
* `UnsetOption(name)`

You're almost never expected to use them directly. For completeness, they are described here.

Configuring the algorithm consists of requesting the set of parameters it needs to have set by using the `GetNeededOptions` method, then setting them using `SetOption`, repeating until the collection returned by `GetNeededOptions` is empty. Omitting the second argument in `SetOption` sets the default value if one is defined. This call is used when the user does not provide the parameter value themselves.

In real code, you're not expected to write the configuration procedure on your own. In Python, the configuration values are provided as keyword arguments. In testing, you can supply the parameter values using `ConfigureFromMap` from `src/core/algorithms/algo_factory.h`. You're not expected to set the values yourself in any situation, especially not from within the algorithm class's code.

`GetTypeIndex` is used by the Python bindings to determine which C++ type a Python object should be converted to.

`GetPossibleOptions` returns the list of all parameters an algorithm may need.

`GetDescription` returns the description of a parameter, as defined at construction time.

`UnsetOption` should be used in `ConfigureFromMap` in case of an error to reset the parameters that were set, but this is currently not implemented. It is also part of the outdated pipeline functionality (see below).

There are also `*IsRequired*` and `OptionIsSet` methods, but they should be removed and other methods should be used. Do not use any of these methods.

## Specifying an algorithm's configuration

In addition to the public configuration methods, the algorithm classes can use the following methods to specify their corresponding algorithm's configuration:
* `MakeOptionsAvailable(parameter_names)`
* `MakeExecuteOptsAvailable()`
* `RegisterOption(parameter_object)`

`MakeOptionsAvailable` tells the outside world that the algorithm's object needs values for some parameters. It is expected that the parameter names passed here are the **initial parameters** for either stage, i.e. they will be returned if `GetNeededOptions` is called before any parameters are set at one of the stages.

`MakeExecuteOptsAvailable` is expected to make a single `MakeOptionsAvailable` call with the initial parameters for the execution stage. The method is called during execution of `LoadData` after `LoadDataInternal`.

`RegisterOption` is passed an `Option<T>` object that defines a parameter. All parameters are expected to be defined using this method before the algorithm object construction finishes.

## `config::Option<T>`

A parameter object specifies a parameter and is defined by the pointer to the value it controls, name, and description. In addition to that, a parameter object may calculate its algorithm parameter's default value, have validation and normalization functions, and have dependent parameters that appear after it has been set if a condition holds.

An `Option<T>` object is expected to be constructed as `Option{&pointer, name, description}`, possibly with a function supplying its default value as the fourth argument.

Names are expected to take the form of variables in `src/core/config/names.h`, descriptions are expected to take the form of variables from `src/core/config/descriptions.h`. The latter file is always included with the former, so you almost certainly want to include `src/core/config/names_and_descriptions.h` when specifying parameters.

The pointer supplied as the first argument is usually a field of the algorithm's object, and its type is the template parameter.

The parameter's default value can be specified as the fourth constructor argument (`Option{&field, name, desc, default_value}`). If the value depends on something (for example, values of other parameters), you can specify a function that calculates and returns the default value instead.

> [!IMPORTANT]
> You may encounter issues when using integer type parameters and specifying the default value (`Option{&number_of_something, name, description, 0ul}`). We need to implement a [deduction guide](https://en.cppreference.com/cpp/language/class_template_argument_deduction#User-defined_deduction_guides) here, but for now just specify the appropriate [suffix](https://en.cppreference.com/cpp/language/integer_literal#The_type_of_the_literal) for the literal (`0` is an `int`, use `0ul` for unsigned long) to avoid CTAD-related errors.

The normalization function is supposed to transform the value supplied by the user into a more convenient form. For example, sorting and deduplicating a list of indices. The normalization function is specified using the `SetNormalizeFunc` method. The function accepts a (non-const) reference to the value and is supposed to change it through that reference. Avoid throwing exceptions here, unless there is no better way.

The validation function checks that the value supplied by the user is correct. If it is not, the function should throw a `ConfigurationError` describing what is incorrect, the description being supplied as the first constructor argument of the exception object. The description should include what values are valid and, ideally, contain the incorrect value along with suggesting how to correct it. This function is specified using the `SetValueCheck` method. The function accepts a `const` reference to the value. The value is passed to this function after the normalization function (if any) has been called on it.

The dependent parameters mechanism is meant to deal with the situation where specifying some parameters doesn't make sense (for example, specifying the "n" parameter when the selected metric is not using [n-grams](https://en.wikipedia.org/wiki/N-gram)) or when validation, default calculation, normalization, or a dependent parameter condition (see below) depends on other parameters. For example, checking that a column index does not go out of range depends on a table having been parsed, so it must be provided after the table. This mechanism is controlled by the (incorrectly named) `SetConditionalOpts` method.

The method accepts a vector (should be changed to `std::initializer_list`) of `(condition, parameter names)` pairs. The condition is a function that accepts a `const` reference to the value (assumed valid and normalized) and returns a bool specifying if it satisfies the condition.

After the value is checked for validity, the configuration mechanism iterates through this vector **in-order**. The iteration is stopped as soon as one condition is satisfied and the parameters named in the second element of the pair will be returned among the needed on the next `GetNeededOptions` call. If an empty function is passed as the condition, it is treated as always true (and thus the pair that has it should be placed last in the vector). The condition functions are not expected to throw exceptions.

A parameter that does not appear in the second element of any pair passed to a `SetConditionalOpts` method call must be an initial parameter for one of the algorithm's stages.

All the methods described above return the parameter object itself and can thus be chained in the following manner:
```cpp
    RegisterOption(Option{&ptr, name, description, default_function_or_value}
        .SetNormalizeFunc(normalize)
        .SetValueCheck(validate)
        .SetConditionalOpts({
            {condition1, {name2, name3, name4}},
            {{}, {name3, name4}}}));
```
This is how all parameters are expected to be registered: construction and all methods called in-place, without using variables for intermediate results.

## `RegisterOptions`

For ease of comprehension, please confine everything related to the parameter logic (checks, normalization, dependent parameters) to a `RegisterOptions` private method that is called inside the algorithm class's constructor. Especially avoid separate methods that just check the parameter values, `Option<T>` already provides the tools for that. If some functions you provide to them depend on having multiple parameter values, use `SetConditionalOpts`.

For convenience and to avoid having to use excessive namespace qualifications for `config::Option`, names, and descriptions, you should use the `DESBORDANTE_OPTION_USING` macro, defined in `src/core/config/option_using.h` as the first line of this method.

In complex configuration specifications, there can be a lot of lambdas. For readability and consistency, do not specify them in-place. Instead, assign them to a variable and pass that variable to the method you need.

Structure the `RegisterOptions` method as `DESBORDANTE_OPTION_USING`, followed by lambdas, followed by `RegisterOption` method calls. Put the parameters that are not dependent on anything first, followed by their dependents, etc. Assume the method is going to be read top-to-bottom and make it as clear as possible what configuration is specified.

## Overall configuration specification guidelines

Your algorithm object's constructor should have a `RegisterOptions()` call followed by `MakeOptionsAvailable({...})` specifying the parameters that are needed initially (the `Option<T>` functions of which do not depend on other parameters) at the preprocessing stage. If you have other code in the constructor, do not separate these lines by it.

If your algorithm has execution stage parameters, override `MakeExecuteOptsAvailable()` with a `MakeOptionsAvailable({initial execution stage parameter names})` method call.

## Deprecated pipelines

There used to be a single pipeline called `TypoMiner` inside C++ code. Some kludgy code was tacked onto the existing configuration system with the expectation that we will support pipelines eventually, but that went nowhere. The methods defined in the course of this were `ExcludeOptions`, `SetExternalOption`, `GetExternalTypeIndex`, `AddSpecificNeededOptions`. `ExecutePrepare` (the sequence of actions after `LoadDataInternal`) was exposed to support this.

DO NOT CREATE NEW PIPELINES. DO NOT USE PIPELINE METHODS. DO NOT CALL `ExecutePrepare`.

Pipeline-like code complicates reasoning and does not work entirely correctly because not all parameters that will need to be set are registered at construction time. If you want to have one algorithm use the output of another, pass the output as a parameter.

## A note on symbol visibility

Make sure to use `DESBORDANTE_EXPORT` (defined in `src/core/util/export.h`) on all the (non-C++-standard) types that are used as the template parameter for `config::Option<T>` to avoid linking issues on MacOS due to symbol visibility. They typically manifest as either ["Incorrect type for option ..."](https://github.com/Desbordante/desbordante-core/blob/11e30c19b2a0568f606190dddf50e6296b7b5bbd/src/core/config/option.h#L152) or ["Cannot get type for option ..."](https://github.com/Desbordante/desbordante-core/blob/11e30c19b2a0568f606190dddf50e6296b7b5bbd/src/python_bindings/py_util/py_to_any.cpp#L249) errors.

## Using `StdParamsMap`

Make sure the types of values used as the `std::unordered_map::mapped_type` during construction (second elements in the pairs) are exactly the ones needed by the algorithm, not just convertible to it. If you're getting the ["Incorrect type for option ..."](https://github.com/Desbordante/desbordante-core/blob/11e30c19b2a0568f606190dddf50e6296b7b5bbd/src/core/config/option.h#L152) error, this is what you need to check first of all. A notable example is using the wrong integer literal (e.g. the algorithm object expects an `unsigned int` but `0`, which is an `int`, is passed).

## Internal Python methods

You may also notice methods like `_set_option` and `_get_needed_options` on the Python algorithm objects. These are not meant to be used in normal circumstances and are supposed to be utilized in some internal scripts like [the CLI](https://github.com/Desbordante/desbordante-cli/blob/a7398ed4cfb1827ba2784102ebcb00912630589d/src/cli.py#L757). They are just wrappers for the corresponding methods described above.

## Common configuration scenarios

### I need to compare values of several parameters

Use .SetConditionalOpts (see above) to enforce order, and perform the check in the last parameter in the dependency chain. It doesn't matter if the parameters are independent, their checks are not.

### One-of

Expose one parameter, set a special default value and use a condition that checks if that was the value specified in `SetConditionalOpts`, exposing the other parameter if so. Alternatively, consider if using a separate parameter to pick which to use makes more sense.

TODO: reviewer checklist

TODO: Python -> any conversions