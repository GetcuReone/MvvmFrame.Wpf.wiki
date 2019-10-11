# ViewModel
Another main part of the library. It contains a set of simple APIs to work with your view-models.
The main in this part will be the class ViewModelBase. All your view-models should be inherited from it. A class is an inheritor of a class [FactoryBase](https://github.com/GetcuReone/ComboPatterns/wiki/ComboPatterns.AFAP) and has all its advantages.

## Properties

### NavigationManager
An instance of the class responsible for navigation between pages and view-models (common for models working with one frame)

### UiServices
Service storage object. Stores information about UI services

### Options
Settings for view-model behavior when changing properties

## Methods

### OnLoadPageAsync
Called when the page is drawn and ready to go (protected class method)

### OnLeavePageAsync
Called when the page leaves the frame (protected class method)

### OnGoPageAsync
Called when a page loads in a frame (protected class method)

### OnErrors
Called if errors occurred while changing the class property

### Initialize
Called before page initialization (protected class method)

### SetPropertyValue
Property modifying method (protected class method)

### GetModel
Returns the model attached to the current view-model

### GetViewModel
Returns a view-model attached to the same frame as the current view-model

### BindModel
Binds the model to the current view-model

### Verification
The method is called when the property changes (do not call if Options.UseVerification is true)

### Navigate
Starts navigation to the specified page

### CreateViewModel
Creates a view-model attached to the specified frame.

## How to use it?
We will need the experience from the example [here](https://github.com/GetcuReone/MvvmFrame.Wpf/wiki/Page)

### How to create a view-model and display a page?
1. In the project, create a subfolder 'ViewModels'
2. Create a class 'HomeViewModel' and inherit it from the class 'ViewModelBase'. Add property 'Title'
~~~~
namespace Example_MvvmFrame.Wpf.ViewModels
{
    public class HomeViewModel: ViewModelBase
    {
        public string Title { get => _title; set => SetPropertyValue(ref _title, value); }
        private string _title = "Is Home page";
    }
}
~~~~
I draw your attention, property values are set through a special Method
3. Change the layout of our page as follows
~~~~
<Page
    x:Class="Example_MvvmFrame.Wpf.Pages.HomePage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:local="clr-namespace:Example_MvvmFrame.Wpf.Pages"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:view_models="clr-namespace:Example_MvvmFrame.Wpf.ViewModels"
    Title="HomePage"
    d:DataContext="{d:DesignInstance view_models:HomeViewModel,
                                     IsDesignTimeCreatable=True}"
    d:DesignHeight="450"
    d:DesignWidth="800"
    mc:Ignorable="d">

    <Grid Background="Azure">
        <StackPanel Orientation="Horizontal">
            <TextBlock FontSize="24" Text="{Binding Title}" />
        </StackPanel>
    </Grid>
</Page>
~~~~
4. Add the frame to the main window
~~~~
<Window
    x:Class="Example_MvvmFrame.Wpf.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:local="clr-namespace:Example_MvvmFrame.Wpf"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    Title="MainWindow"
    Width="800"
    Height="450"
    Loaded="Window_Loaded"
    mc:Ignorable="d">
    <Grid>
        <Frame x:Name="mainFrame" NavigationUIVisibility="Hidden" />
    </Grid>
</Window>
~~~~
5. Now we need to handle the loading of the window
~~~~
namespace Example_MvvmFrame.Wpf
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void Window_Loaded(object sender, RoutedEventArgs e)
        {
            HomeViewModel homeViewModel = ViewModelBase.CreateViewModel<HomeViewModel>(mainFrame);
            ViewModelBase.Navigate<HomePage>(homeViewModel);
        }
    }
}
~~~~
Now you can run the application and see