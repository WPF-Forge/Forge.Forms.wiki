## `ActionElement`

```csharp
public class Forge.Forms.FormBuilding.Defaults.ActionElement
    : ContentElement

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | Action |  | 
| `IValueProvider` | ActionInterceptor |  | 
| `IValueProvider` | ActionParameter |  | 
| `IValueProvider` | ClosesDialog |  | 
| `IValueProvider` | IsCancel |  | 
| `IValueProvider` | IsDefault |  | 
| `IValueProvider` | IsEnabled |  | 
| `IValueProvider` | IsLoading |  | 
| `IValueProvider` | IsPrimary |  | 
| `IValueProvider` | IsReset |  | 
| `IValueProvider` | Validates |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<IActionInterceptor>` | InterceptorChain | Global action interceptor chain.  Pipes each interceptor output to the next one from left to right. | 


## `ActionPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.ActionPresenter
    : BindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICommand` | Command |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | CommandProperty |  | 


## `BooleanField`

```csharp
public class Forge.Forms.FormBuilding.Defaults.BooleanField
    : DataFormField

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsSwitch |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 


## `BreakElement`

```csharp
public class Forge.Forms.FormBuilding.Defaults.BreakElement
    : FormElement

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | Height |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


## `BreakPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.BreakPresenter
    : BindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider

```

## `CardElement`

```csharp
public class Forge.Forms.FormBuilding.Defaults.CardElement
    : FormElement

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 


## `CardPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.CardPresenter
    : BindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider

```

## `CheckBoxPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.CheckBoxPresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `ConvertedField`

```csharp
public class Forge.Forms.FormBuilding.Defaults.ConvertedField
    : DataFormField

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Func<IResourceContext, IErrorStringProvider>` | ConversionErrorMessage |  | 
| `ReplacementPipe` | ReplacementPipe |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


## `ConvertedPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.ConvertedPresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `DateField`

```csharp
public class Forge.Forms.FormBuilding.Defaults.DateField
    : DataFormField

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 


## `DatePresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.DatePresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `DividerElement`

```csharp
public class Forge.Forms.FormBuilding.Defaults.DividerElement
    : FormElement

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | HasMargin |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


## `DividerPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.DividerPresenter
    : BindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider

```

## `HeadingElement`

```csharp
public class Forge.Forms.FormBuilding.Defaults.HeadingElement
    : ContentElement

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 


## `HeadingPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.HeadingPresenter
    : BindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider

```

## `PasswordPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.PasswordPresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `SelectionField`

```csharp
public class Forge.Forms.FormBuilding.Defaults.SelectionField
    : DataFormField

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | DisplayPath |  | 
| `IValueProvider` | ItemsSource |  | 
| `IValueProvider` | ItemStringFormat |  | 
| `IValueProvider` | SelectionType |  | 
| `IValueProvider` | ValuePath |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


## `SelectionPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.SelectionPresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `SliderField`

```csharp
public class Forge.Forms.FormBuilding.Defaults.SliderField
    : DataFormField

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | IsDiscrete |  | 
| `IValueProvider` | Maximum |  | 
| `IValueProvider` | Minimum |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


## `SliderPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.SliderPresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `StringField`

```csharp
public class Forge.Forms.FormBuilding.Defaults.StringField
    : DataFormField

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | IsMultiline |  | 
| `Boolean` | IsPassword |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


## `StringPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.StringPresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `SwitchPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.SwitchPresenter
    : ValueBindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

## `TextElement`

```csharp
public class Forge.Forms.FormBuilding.Defaults.TextElement
    : ContentElement

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 


## `TextPresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.TextPresenter
    : BindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider

```

## `TitleElement`

```csharp
public class Forge.Forms.FormBuilding.Defaults.TitleElement
    : ContentElement

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 


## `TitlePresenter`

```csharp
public class Forge.Forms.FormBuilding.Defaults.TitlePresenter
    : BindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider

```

