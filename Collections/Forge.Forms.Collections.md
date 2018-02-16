## `DynamicDataGrid`

```csharp
public class Forge.Forms.Collections.DynamicDataGrid
    : Control, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanUserAdd |  | 
| `Boolean` | CanUserEdit |  | 
| `Boolean` | CanUserRemove |  | 
| `String` | ClearFiltersMessage |  | 
| `String` | CreateDialogNegativeContent |  | 
| `Nullable<PackIconKind>` | CreateDialogNegativeIcon |  | 
| `String` | CreateDialogPositiveContent |  | 
| `Nullable<PackIconKind>` | CreateDialogPositiveIcon |  | 
| `Int32` | CurrentPage |  | 
| `IEnumerable<Object>` | DatagridSelectedItems |  | 
| `DialogOptions` | DialogOptions |  | 
| `String` | ExcludeItemsMessage |  | 
| `IFormBuilder` | FormBuilder |  | 
| `DynamicDataGridHeaderStyle` | HeaderStyle |  | 
| `String` | IncludeItemsMessage |  | 
| `Boolean` | IsDeleteButtonVisible |  | 
| `Boolean` | IsFilterButtonVisible |  | 
| `Boolean` | IsFilteringCaseSensitive |  | 
| `Boolean` | IsFilteringEnabled |  | 
| `Int32` | ItemsOnPage |  | 
| `Int32` | ItemsPerPage |  | 
| `IEnumerable` | ItemsSource |  | 
| `Int32` | LastPage |  | 
| `ICommand` | MoveBackCommand |  | 
| `ICommand` | MoveFirstCommand |  | 
| `ICommand` | MoveLastCommand |  | 
| `ICommand` | MoveNextCommand |  | 
| `ICommand` | MoveToPageCommand |  | 
| `IEnumerable<String>` | PaginationPageNumbers |  | 
| `String` | RemoveDialogNegativeContent |  | 
| `Nullable<PackIconKind>` | RemoveDialogNegativeIcon |  | 
| `String` | RemoveDialogPositiveContent |  | 
| `Nullable<PackIconKind>` | RemoveDialogPositiveIcon |  | 
| `String` | RemoveDialogTextContent |  | 
| `String` | RemoveDialogTitleContent |  | 
| `String` | RowsPerPageText |  | 
| `IList<Object>` | SelectedItems |  | 
| `Object` | TargetDialogIdentifier |  | 
| `String` | Title |  | 
| `ICommand` | ToggleFilterCommand |  | 
| `Int32` | TotalItems |  | 
| `String` | UpdateDialogNegativeContent |  | 
| `Nullable<PackIconKind>` | UpdateDialogNegativeIcon |  | 
| `String` | UpdateDialogPositiveContent |  | 
| `Nullable<PackIconKind>` | UpdateDialogPositiveIcon |  | 
| `CollectionViewSource` | ViewSource |  | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `PropertyChangedEventHandler` | PropertyChanged |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnApplyTemplate() |  | 
| `void` | OnPropertyChanged(`String` propertyName = null) |  | 
| `void` | UpdateHeaderButton() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<IAddActionInterceptor>` | AddInterceptorChain |  | 
| `DependencyProperty` | CanUserAddProperty |  | 
| `DependencyProperty` | CanUserEditProperty |  | 
| `DependencyProperty` | CanUserRemoveProperty |  | 
| `DependencyProperty` | ClearFiltersMessageProperty |  | 
| `DependencyProperty` | CreateDialogNegativeContentProperty |  | 
| `DependencyProperty` | CreateDialogNegativeIconProperty |  | 
| `DependencyProperty` | CreateDialogPositiveContentProperty |  | 
| `DependencyProperty` | CreateDialogPositiveIconProperty |  | 
| `RoutedCommand` | CreateItemCommand |  | 
| `DependencyProperty` | CurrentPageProperty |  | 
| `DependencyProperty` | DialogOptionsProperty |  | 
| `DependencyProperty` | ExcludeItemsMessageProperty |  | 
| `DependencyProperty` | FormBuilderProperty |  | 
| `DependencyProperty` | HasCheckboxesColumnProperty |  | 
| `DependencyProperty` | HeaderStyleProperty |  | 
| `DependencyProperty` | IncludeItemsMessageProperty |  | 
| `DependencyProperty` | IsDeleteButtonVisibleProperty |  | 
| `DependencyProperty` | IsFilterButtonVisibleProperty |  | 
| `DependencyProperty` | IsFilteringCaseSensitiveProperty |  | 
| `DependencyProperty` | IsFilteringEnabledProperty |  | 
| `DependencyProperty` | ItemsSourceProperty |  | 
| `DependencyProperty` | MoveBackCommandProperty |  | 
| `DependencyProperty` | MoveFirstCommandProperty |  | 
| `DependencyProperty` | MoveLastCommandProperty |  | 
| `DependencyProperty` | MoveNextCommandProperty |  | 
| `DependencyProperty` | MoveToPageCommandProperty |  | 
| `DependencyProperty` | RemoveDialogNegativeContentProperty |  | 
| `DependencyProperty` | RemoveDialogNegativeIconProperty |  | 
| `DependencyProperty` | RemoveDialogPositiveContentProperty |  | 
| `DependencyProperty` | RemoveDialogPositiveIconProperty |  | 
| `DependencyProperty` | RemoveDialogTextContentProperty |  | 
| `DependencyProperty` | RemoveDialogTitleContentProperty |  | 
| `List<IRemoveActionInterceptor>` | RemoveInterceptorChain |  | 
| `RoutedCommand` | RemoveItemCommand |  | 
| `DependencyProperty` | RowsPerPageTextProperty |  | 
| `DependencyProperty` | TargetDialogIdentifierProperty |  | 
| `DependencyProperty` | TitleProperty |  | 
| `DependencyProperty` | ToggleFilterCommandProperty |  | 
| `DependencyProperty` | UpdateDialogNegativeContentProperty |  | 
| `DependencyProperty` | UpdateDialogNegativeIconProperty |  | 
| `DependencyProperty` | UpdateDialogPositiveContentProperty |  | 
| `DependencyProperty` | UpdateDialogPositiveIconProperty |  | 
| `List<IUpdateActionInterceptor>` | UpdateInterceptorChain |  | 
| `RoutedCommand` | UpdateItemCommand |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | <ExecuteRemoveItem>g__DoInterceptions|178_0(`IRemoveActionContext` context) |  | 


## `DynamicDataGridHeaderStyle`

```csharp
public enum Forge.Forms.Collections.DynamicDataGridHeaderStyle
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Standard |  | 
| `1` | Alternative |  | 
| `2` | AlternativeColored |  | 


## `GridField`

```csharp
public class Forge.Forms.Collections.GridField
    : DataFormField

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | AddItemCommand |  | 
| `IValueProvider` | EditItemCommand |  | 
| `IValueProvider` | RemoveItemCommand |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


## `GridPresenter`

```csharp
public class Forge.Forms.Collections.GridPresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `RelayCommand`

```csharp
public class Forge.Forms.Collections.RelayCommand
    : ICommand

```

Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler` | CanExecuteChanged |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanExecute(`Object` parameter) |  | 
| `void` | Execute(`Object` parameter) |  | 


