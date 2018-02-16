## `ActionContext`

```csharp
public class Forge.Forms.ActionContext
    : IActionContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Action |  | 
| `Object` | ActionParameter |  | 
| `Object` | Context |  | 
| `Object` | Model |  | 
| `IResourceContext` | ResourceContext |  | 


## `ActionEventArgs`

```csharp
public class Forge.Forms.ActionEventArgs
    : EventArgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IActionContext` | ActionContext |  | 


## `Alert`

```csharp
public class Forge.Forms.Alert
    : DialogBase, IActionHandler, INotifyPropertyChanged

```

## `Confirmation`

```csharp
public class Forge.Forms.Confirmation
    : DialogBase, IActionHandler, INotifyPropertyChanged

```

## `DialogOptions`

```csharp
public class Forge.Forms.DialogOptions
    : INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<String>` | EnvironmentFlags | Gets or sets the environment flags | 
| `IFormBuilder` | FormBuilder |  | 
| `Double` | HeadingFontSize |  | 
| `Double` | Height |  | 
| `Thickness` | Padding |  | 
| `Double` | TextFontSize |  | 
| `Double` | TitleFontSize |  | 
| `Double` | Width |  | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `PropertyChangedEventHandler` | PropertyChanged |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnPropertyChanged(`String` propertyName = null) |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DialogOptions` | Default |  | 


## `DialogResult`

```csharp
public class Forge.Forms.DialogResult

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Action |  | 
| `Object` | ActionParameter |  | 
| `Object` | Model |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `DialogResult<T>` | MakeGeneric() |  | 


## `DialogResult<T>`

```csharp
public class Forge.Forms.DialogResult<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Action |  | 
| `Object` | ActionParameter |  | 
| `T` | Model |  | 


## `IActionContext`

```csharp
public interface Forge.Forms.IActionContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Action |  | 
| `Object` | ActionParameter |  | 
| `Object` | Context |  | 
| `Object` | Model |  | 
| `IResourceContext` | ResourceContext |  | 


## `IActionHandler`

```csharp
public interface Forge.Forms.IActionHandler

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | HandleAction(`IActionContext` actionContext) |  | 


## `IActionInterceptor`

```csharp
public interface Forge.Forms.IActionInterceptor

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IActionContext` | InterceptAction(`IActionContext` actionContext) |  | 


## `IModelContext`

```csharp
public interface Forge.Forms.IModelContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | NewModel |  | 
| `IResourceContext` | ResourceContext |  | 


## `IModelHost`

```csharp
public interface Forge.Forms.IModelHost

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<DialogResult<T>>` | For(`T` model) |  | 
| `Task<DialogResult>` | For(`Type` type) |  | 
| `Task<DialogResult>` | For(`IFormDefinition` formDefinition) |  | 


## `IModelInterceptor`

```csharp
public interface Forge.Forms.IModelInterceptor

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IModelContext` | Intercept(`IModelContext` modelContext) |  | 


## `ModelContext`

```csharp
public class Forge.Forms.ModelContext
    : IModelContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | NewModel |  | 
| `IResourceContext` | ResourceContext |  | 


## `ModelHostExtensions`

```csharp
public static class Forge.Forms.ModelHostExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<DialogResult<T>>` | For(this `IModelHost` modelHost) |  | 


## `ModelState`

Provides utilities for bound models.
```csharp
public static class Forge.Forms.ModelState

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ClearValidationErrors(`Object` model) | Clear validation errors from source properties. | 
| `void` | ClearValidationErrors(`Object` model, `String[]` properties) | Clear validation errors from source properties. | 
| `BindingExpressionBase[]` | GetBindings(`Object` model) |  | 
| `Boolean` | IsModel(`Object` value) |  | 
| `Boolean` | Reset(`Object` model, `String[]` properties) | Attempts to reset object properties to default values.  Does nothing if object is not part of any generated form. | 
| `Boolean` | Reset(`Object` model) | Attempts to reset object properties to default values.  Does nothing if object is not part of any generated form. | 
| `void` | UpdateFields(`Object` model) | Updates form fields with model values.  Has a similar effect to `System.ComponentModel.INotifyPropertyChanged`. | 
| `void` | UpdateFields(`Object` model, `String[]` properties) | Updates form fields with model values.  Has a similar effect to `System.ComponentModel.INotifyPropertyChanged`. | 
| `Boolean` | Validate(`Object` model) | Validates source by flushing bindings. | 
| `Boolean` | Validate(`Object` model, `String[]` properties) | Validates source by flushing bindings. | 


## `Prompt<T>`

```csharp
public class Forge.Forms.Prompt<T>
    : DialogBase, IActionHandler, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<PackIconKind>` | Icon |  | 
| `String` | Name |  | 
| `String` | ToolTip |  | 
| `T` | Value |  | 


## `Show`

```csharp
public static class Forge.Forms.Show

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IModelHost` | Dialog() |  | 
| `IModelHost` | Dialog(`DialogOptions` options) |  | 
| `IModelHost` | Dialog(`Double` width) |  | 
| `IModelHost` | Dialog(`Object` dialogIdentifier) |  | 
| `IModelHost` | Dialog(`Object` dialogIdentifier, `Object` context) |  | 
| `IModelHost` | Dialog(`Object` dialogIdentifier, `DialogOptions` options) |  | 
| `IModelHost` | Dialog(`Object` dialogIdentifier, `Double` width) |  | 
| `IModelHost` | Dialog(`Object` dialogIdentifier, `Object` context, `DialogOptions` options) |  | 
| `IModelHost` | Dialog(`Object` dialogIdentifier, `Object` context, `Double` width) |  | 
| `IModelHost` | Window() |  | 
| `IModelHost` | Window(`Object` context) |  | 
| `IModelHost` | Window(`WindowOptions` options) |  | 
| `IModelHost` | Window(`Double` width) |  | 
| `IModelHost` | Window(`Object` context, `WindowOptions` options) |  | 
| `IModelHost` | Window(`Object` context, `Double` width) |  | 


## `Snapshot`

```csharp
public class Forge.Forms.Snapshot

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Type` | ObjectType |  | 
| `DateTime` | SnapshotTime |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Apply(`Object` model) |  | 


## `WindowOptions`

```csharp
public class Forge.Forms.WindowOptions
    : DialogOptions, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanResize |  | 
| `Boolean` | ShowCloseButton |  | 
| `Boolean` | ShowMaxRestoreButton |  | 
| `Boolean` | ShowMinButton |  | 
| `String` | Title |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `WindowOptions` | Default |  | 


