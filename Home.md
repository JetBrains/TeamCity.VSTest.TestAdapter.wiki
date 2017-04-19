# Test .net code with TeamCity

TeamCity provides a lot of capabilities when we are talking about running tests. One of its of benefits is the ability to report test results in a usable form after the tests have finished. Moreover, TeamCity can report test results on-the-fly, while testing is in progress. Since the test time can be significant, it is preferable to have fast feedback. And what we have now?

Microsoft has presented its [vision](https://docs.microsoft.com/en-us/dotnet/articles/core/testing/unit-testing-with-dotnet-test) on how a testing should looks like in .net. This approach works fine for all target frameworks as well as for multiple frameworks in one time. Which is even better so this is what it works for any test engine which has test adapter:
* [MS tests](https://www.nuget.org/packages/MSTest.TestAdapter)
* [xunit tests](https://www.nuget.org/packages/xunit.runner.visualstudio)
* [or some other test engine](https://www.nuget.org/packages/DevTeam.TestAdapter)

In few words, a test project should have as minimum three additional package references:
* [Microsoft.NET.Test.Sdk](https://www.nuget.org/packages/Microsoft.NET.Test.Sdk/) - contains the MSbuild targets and properties for test projects and marks a project like a test project.
* Test Framework - contains a set of attributes or something highlighting tests
* Test Adapter - contains a test adapter which adapts a selected test engine for the test platform.

And this is enough to run tests locally or in on any CI, but it is better if CI provides 	
desirable feedback and results of tests in an usable form like we mentioned before. To support a TeamCity integration JetBrains in its turn has provided another one [NuGet package](https://www.nuget.org/packages/TeamCity.VSTest.TestAdapter). It contains special logger wich integrates to the test platform and sends [text messages](https://confluence.jetbrains.com/display/TCD10/Build+Script+Interaction+with+TeamCity) to a TeamCity server. Thus to turn on an integration just add another one package reference to [TeamCity VSTest Adapter](https://www.nuget.org/packages/DevTeam.TestAdapter). To note this package does not impact on tests when they are running locally - only under TeamCity. For example the test project could be looks like:

The [project file](https://github.com/JetBrains/TeamCity.VSTest.TestAdapter/blob/master/Samples/MS.Tests/MS.Tests.csproj) for a MS test project could look like:

```xml
<Project Sdk="Microsoft.NET.Sdk">
...
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="15.0.0" />
    <PackageReference Include="MSTest.TestAdapter" Version="..." />
    <PackageReference Include="MSTest.TestFramework" Version="..." />
    <PackageReference Include="TeamCity.VSTest.TestAdapter" Version="..." />    
  </ItemGroup>
...
</Project>
```

To configure build project on TeamCity you could use [TeamCity plugin for .NET Core projects](https://github.com/JetBrains/teamcity-dotnet-plugin), like in the following [example](https://teamcity.jetbrains.com/viewType.html?buildTypeId=TeamCityPluginsByJetBrains_TeamCityVSTestTestAdapter_MS_Tests), where a test project containing one class [UnitTests](https://github.com/JetBrains/TeamCity.VSTest.TestAdapter/blob/master/Samples/MS.Tests/UnitTests.cs):

```CSharp
namespace MS.Tests
{
    using System;
    using Microsoft.VisualStudio.TestTools.UnitTesting;

    [TestClass]
    public class UnitTests
    {
        [TestMethod, Ignore]
        public void TestIgnored()
        {
        }

        [TestMethod]
        public void TestPassed()
        {
            Console.WriteLine("some text");
        }
    }
}
```

and the TeamCity page for step of tests might have the form:

![](https://github.com/JetBrains/TeamCity.VSTest.TestAdapter/blob/master/Samples/MS.Tests/Docs/TeamCityStep.png)

after a build run, TeamCity shows a test results:

![](https://github.com/JetBrains/TeamCity.VSTest.TestAdapter/blob/master/Samples/MS.Tests/Docs/TeamCityTestsResult.png)

This .net project has two target platforms net45, netcoreapp1.0, that is why each test are running for boths framework and you can see several results per test. See more about TeamCity plugin for .NET Core projects [here](https://blog.jetbrains.com/teamcity/2016/11/teamcity-dotnet-core/). Also it is possible to use others TeamCity build runners like [Command Line Runner](https://confluence.jetbrains.com/display/TCD10/Command+Line). 

## Links
* [Test platform on GitHub](https://github.com/Microsoft/vstest)
* [.NET Core command-line interface tools](https://docs.microsoft.com/en-us/dotnet/articles/core/tools/)
* [How dotnet test works?](http://codito.in/how-dotnet-test-works/)
* [TeamCity service messages](http://confluence.jetbrains.net/display/TCDL/Build+Script+Interaction+with+TeamCity#BuildScriptInteractionwithTeamCity-ServiceMessages)
