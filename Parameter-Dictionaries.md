# Rationale

Albeit POSIX convention for command-line configuration options has proven to be efficient and versatile way to steere applications. We're trying to enhance its benefits by introducing object model (OM) with corresponding semantics.

As a natural consequence, this object model reveals an easy way to interfere command-line configuration with configuration files (like .ini, YAML, XML). This combination was placed on base layer of OM design and forms multi-leveled parameterisation approach, similar to one provided by `boost::program_options` but (hopefully) simpler.

# Creating a Configuration

Plenty of usage examples may be found at the corresponding unit test source file ([`utils/UnitTests/src/pdict.cpp`](https://github.com/CrankOne/Goo/blob/development/utils/UnitTests/src/pdict.cpp)), helping out to get a basic idea.

To create a particular "configuration", start with instantiating of the `goo::dict::Configuration` class with its name and description. Please, remember that string literals in C++ will be concatenated if were given one just after another. Writing of explainatory description matters!

```C++
# include <goo_dict/configuration.hpp>

int main(int argc, char * argv[]){
    goo::dict::Configuration conf("myConf",
             "Example configuration created for"
             " testing purpose. Many of them will not do much, but"
             " demonstrate goo::dict facility capabilities.");

    // ...here be dragons.

    return 0;
}
```

The `conf` object is now capable to take care of other `goo::dict`'s instances that will represent parameters of your applications. There is no need to remember any additional class to insert a parameter of any type. Instead of creating parameter instances and inserting them as variables, one may utilize a convinient "insertion proxy" object to keep name scope free of redundant declarations:

```C++
conf.insertion_proxy()
    .p<bool>( 'a',  "A logic option that may be set.", true )
    .p<char>( 'b',  "A <char> type parameter" )
    .p<uint8_t>( 'B', "bee", "A <unsigned char> type parameter" )
    .p<float>( "flt", "A <float> parameter" )
    ;
```

This notation may appear somewhat tricky for C++ newbie (no `;` symbol, overloaded template function returning results of similar types), but has proven to deliver perceptible benefits for few practical cases.

The `p<>()` function of the "insertion proxy" object is a willing horse of parameter declaration. Its signature is overloaded many times and template type parameter dispatches compiler to many specializations in order to make argument of particular type. For all primitive C++ types (arithmetic types like `int` or `float`) you may specify name, single-character shortcut, description, and default value in any possible combination (by obvious reasons, either name, shortcut or both have to be present).

There is just few more functions related to insertion proxy that allows one to specify list argument (including list with default values), logical flag (actually, a shortcut of `p<bool>()`) and mark just-defined parameter as required one.

Refer to UT code and Doxygen pages for more information.