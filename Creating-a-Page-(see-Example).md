## Creating JSON
1. In the directory `RecipeRoulette/Data/JSONData` create your JSON file.
2. Add your data to the file. Take care that C# is case sensitive, so the names of the keys in your JSON file must match the case you plan to use in your C# class definition. C# prefers property names start with uppercase letters, so it is recommended that the keys in the JSON file start with uppercase letters as well.
3. An example is provided in the JSONData folder, called example.json.

## Creating a Model
1. In the directory `RecipeRoulette/Data/Models`, create a C# class file for your data model. ex: `ExampleModel.cs`
2. Add the following code to your file, changing ExampleModel to the name of your model class:
```C#
namespace RecipeRoulette.Data.Models
{
    public class ExampleModel
    {

    }
}
```
3. Define properties within the class that match the names of the keys in your JSON file, and data types that match the values.  
ex:
```C#
public string Name { get; set; }
```

## Creating a Data Access Mangaer
1. In the directory `RecipeRoulette/Data/Access`, create a C# class file for your data manager. ex: `ExampleManager.cs`
2. Add the following code to your file, changing any *Example* names to match the names you are using for your data.
```C#
using System;
using RecipeRoulette.Data;
using RecipeRoulette.Data.Models;

namespace RecipeRoulette.Data.Access
{
    public class ExampleManager
    {
        private const string FILEPATH = "./Data/JSONData/example.json";
 
        public List<ExampleModel> Examples { get; }

        public ExampleManager()
        {
            try
            {
                Examples = Utilities.ReadJSON<List<ExampleModel>>(FILEPATH);
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                throw ex;
            }
        }
    }
}
```

## Creating your Razor Page
1. Create two files in the `RecipeRoulette/Pages` directory, a .razor file and .razor.cs file. ex.: `Example.razor` and `Example.razor.cs`
2. Copy the following code into your .razor file to get started, replacing `example` with whatever path you want for your page, and changing the page title to whatever it should be
```C#
@page "/example"

<PageTitle>Example</PageTitle>

@code {

}
```
3. Copy the following code into your .razor.cs file, replacing any `Example` references with the names of the classes you created.
```C#
using RecipeRoulette.Data.Access;
using RecipeRoulette.Data.Models;

namespace RecipeRoulette.Pages
{
    public partial class Example
    {
        private ExampleManager _exampleMgr;

        private ExampleModel _example;

        public Example()
        {
            _exampleMgr = new ExampleManager();
            _example = _exampleMgr.Examples.ElementAt<ExampleModel>(0);
        }
    }
}
```
4. View `Example.razor` for an example of how the mixed HTML and C# code works in action

## Adding your page to the Navigation menu
1. Open the file `RecipeRoulette/Shared/NavMenu.razor`
2. Insert the following `<div>` following the others with the class `nav-item px-3`, changing the href to the page path you defined in your .razor file, and editing the display name to the name of your choice
```C#
<div class="nav-item px-3">
            <NavLink class="nav-link" href="example">
                <span class="oi oi-list-rich" aria-hidden="true"></span> Example
            </NavLink>
        </div>
```

## Your page should now be viewable in the application