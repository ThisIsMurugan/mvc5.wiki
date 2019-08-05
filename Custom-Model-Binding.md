Welcome to the MVC5 wiki!
### MVC 5
## Custom Model Binder
1. class must be inherited from **IModelBinder** interface
1. override the **BindModel(ControllerContext controllerContext, ModelBindingContext bindingContext)** method
1. Decorate this binder with in the Controller. **([ModelBinder(typeof(CustomerModelBinder))] Customer objCustomer)**

