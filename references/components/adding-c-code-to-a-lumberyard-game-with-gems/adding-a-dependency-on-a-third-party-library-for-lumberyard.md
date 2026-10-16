# Adding C\+\+ Code to a Lumberyard Game with Gems: Adding a Dependency on a Third-Party Library for Lumberyard

<a id="source-adding-a-dependency-on-a-third-party-library-for-lumberyard"></a>

You can author a gem that uses a Lumberyard third-party library that some other module is also consuming. To pull it off, wire the dependency into the gem with the Waf `uselib` mechanism, as the sample `wscript` file below shows.

```
def build(bld):
    bld.DefineGem(
        # Add custom build options here
        includes    = [bld.Path('Code/CryEngine/CryAction')],
        use         = ['AzFramework'],
        uselib      = ['AWS_CPP_SDK']
 )
```

For more information, see [Adding Third-Party Libraries](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-adding-third-party-libraries.md) and [Creating Third-Party Library Configuration Files for Waf](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-third-party-library-configurations.md).

**Note**
Since the recursive behavior of `use` can produce linker errors, duplicate symbol errors above all, `uselib` is the safer pick.


Prerequisites: [owning section or bus context](creating-and-configuring-gems.md).
