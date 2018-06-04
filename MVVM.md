# Introduction

The CDP4 implements it's own MVVM framework which is built on top of the popular [ReactiveUI](https://reactiveui.net/) framework. The [Managed Extensibility Framewok](https://docs.microsoft.com/en-us/dotnet/framework/mef/) (MEF) is for Dependecny Injection. The [CDP4 Message Bus](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Dal/CDPMessageBus.cs) is used to notify the framework of changes, primarily changes on model classes. 

> In order to work with the CDP4 MVVM framework it is neccesary to have a basic understanding of the MVVM design pattern, MEF and the ReactiveUI framework. Readers are invited to perform their own research on these topics.

The CDP4 MVVM framework is based on the view-model first approach. In this approach, the View-Model is unaware of the View and the View is not responsible for creating or binding a View-Model to its DataContext. A View is constructed by the [[Navigation Service|Navigation#NavigationServices]] and the DataContext is set to the View-Model.

# ViewModel Base Classes

A view-models is used represent a [Thing](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/Poco/Thing.cs) from the [CDP4 Data Model](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/wiki/CDP4-Data-Model). View-Model classes in the CDP4 MVVM framework need to derive from one the view-model base classes.

## ViewModelBase

The [ViewModelBase](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Mvvm/ViewModelBase.cs) is the base class for all view-model classes that represent a [Thing](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/Poco/Thing.cs). It derives from the [ReactiveObject](https://github.com/reactiveui/ReactiveUI/blob/master/src/ReactiveUI/ReactiveObject.cs) and implements the [IViewModelBase](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Mvvm/IViewModelBase.cs) interface.

The arguments of the view-model constructor are the `Thing` that is represented and the `ISession` the `Thing` *belongs* to. Each change to the thing, that originates from processing changes on a data-source and is sent via the [CDP4 Message Bus](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Dal/CDPMessageBus.cs), is processed by the `ObjectChangeEventHandler` method that updates the `RevisionNumber` property. The `ObjectChangeEventHandler` method is virtual and can hence be overriden by derived classes. These overrides are used to update the properties of these derived classes. The `IsBusy` boolean property can be set to true or false and is used in the GUI to display an hour-glass or so-called `loading` dialog.

## DialogViewModelBase

The [DialogViewModelBase](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Mvvm/DialogViewModelBase.cs) class derives from [ViewModelBase](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Mvvm/ViewModelBase.cs) and is used to represent a dialog that provides the user with a means to `Create`, `Edit`, or `Inspect` a `Thing` instance. A `Thing` cannot be updated, only a clone or copy of a `Thing` can be updated. Dialog view-models can be stacked, allowing a user to perform CRUD on multiple objects in one transaction. Commands, in the form of [ReactiveCommands](https://github.com/reactiveui/ReactiveUI/blob/master/src/ReactiveUI/ReactiveCommand.cs) are used to bind to the buttons on the corresponding View.

## BrowserViewModelBase

The [BrowserViewModelBase](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Mvvm/BrowserViewModelBase.cs) class derives from [ViewModelBase](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Mvvm/ViewModelBase.cs) and is used to represent a browser that displays a list or treeview of `Things` that are contained by the `Thing` the view-model represents. From this view-model existing `Things` can be selected and then be inspected, edited or deleted. Browsers ususaly also support adding new `Things`. Context menu's are loaded and displayed to the user based on right-mouse-click interactions.

## RowViewModelBase

The [RowViewModelBase](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Mvvm/RowViewModelBase.cs) class derives from [ViewModelBase](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Mvvm/ViewModelBase.cs) and is used to represent a row in a list or treeview. Rows can be highlighted using the [HighlightEvent](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition/blob/master/CDP4Composition/Events/HighlightEvent.cs) class. A row view-model can support in-line editing as well as navigation to a dialog. [[Drag-n-Drop]] operations can be started from a row view-model.