Для того что бы было однотипное описание зависимостей у всех модулей, используется ниже указанная структура. 

Рассмотрим на примере кода компонента cart-feature модуля:

```
interface CartFeatureDi {
    @Component(
        dependencies = [FactoryDependencies::class],
        modules = [
            ApplicationScopeDependenciesDiModule::class,
            CartFeatureFragmentProviderDiModule::class
        ]
    )
    @PerFeatureScope
    interface DiComponent : ApplicationScopeDependencies, DiComponentInterface {

        @Component.Factory
        interface Factory {
            fun create(dependencies: FactoryDependencies): DiComponent
        }
    }

    interface FactoryDependencies {
        val rootRouter: RootRouter
        val mainRouter: MainRouter
    }

    interface ApplicationScopeDependencies {
        val appDomainApi: AppDomainApi
        val cartDomainApi: CartDomainApi
    }

    interface DiComponentInterface {
        val fragmentProvider: CartFeatureFragmentProvider
    }
}
```


- `CartFeatureDi` - Интерфейс в котором во вложенных интерфейсах описывается структура компонента текущего градл-модуля и его зависимости.
- `DiComponent` - Интерфейс даггер компонента текущего градл-модуля. Должен наследовать `ApplicationScopeDependencies` (для того что бы автоматом проверялось что этот компонент может предоставить реализации указанных зависимостей). Должен наследовать `DiComponentInterface` (для того что бы родительская фича могда достать то что ей нужно из компонента). Должен включать в аннотации `@Component dependencies = [FactoryDependencies::class]`.
- `FactoryDependencies` - Зависимости реализации которых предоставляются текущему даггер-компоненту через аргумент фабрики при его создании. `DiComponent` должен включать в аннотации `@Component (dependencies = [FactoryDependencies::class])`
- `ApplicationScopeDependencies` - Зависимости реализации которых текущий даггер-компонент может достать из `ApplicationScopeApiHolder`. `DiComponent` должен наследовать `ApplicationScopeDependencies`, для того что бы уметь предостаавлять эти зависимости классам текущего модуля. То как текущий компонент получает реализации этих зависимостей описано в соответствующем даггер-модуле `ApplicationScopeDependenciesDiModule` расположенным рядом с компонентом.
- `DiComponentInterface` - Содержит сущности создающиеся внутри компонента и реализации которых родительская фича может достать из текущего даггер-компонента. `DiComponent` должен наследовать `DiComponentInterface`, что бы через его методы снаружи можно было вынуть нужные реализации.
