Для того что бы было однотипное описание зависимостей у всех модулей, используется ниже указанная структура. 

Так же к каждой сущности из этой структуры есть соответствующая аннотация в описании которой рассказано за что эта сущность отвечает. Плюс на основе этих аннотаций можно будет написать правила для detekt для проверки правильности оформления указанной структуры.

Рассмотрим на примере кода компонента cart-feature модуля:

```
@Doc.Structure
interface CartFeatureDi {
    @Component(
        dependencies = [FactoryDependencies::class],
        modules = [
            ApplicationScopeDependenciesDiModule::class,
            CartFeatureFragmentProviderDiModule::class
        ]
    )
    @PerFeatureScope
    @Doc.Structure.DiComponent
    interface DiComponent : ApplicationScopeDependencies, DiComponentInterface {

        @Component.Factory
        interface Factory {
            fun create(dependencies: FactoryDependencies): DiComponent
        }
    }

    @Doc.Structure.FactoryDependencies
    interface FactoryDependencies {
        val rootRouter: RootRouter
        val mainRouter: MainRouter
    }

    @Doc.Structure.ApplicationScopeDependencies
    interface ApplicationScopeDependencies {
        val appDomainApi: AppDomainApi
        val cartDomainApi: CartDomainApi
    }

    @Doc.Structure.DiComponentInterface
    interface DiComponentInterface {
        val fragmentProvider: CartFeatureFragmentProvider
    }
}
```


- `CartFeatureDi` - Интерфейс в котором во вложенных интерфейсах описывается структура компонента текущего градл-модуля и его зависимости.
- `DiComponent` - Интерфейс даггер компонента текущего градл-модуля. Должен наследовать `ApplicationScopeDependencies` (для того что бы автоматом проверялось что этот компонент может предоставить реализации указанных зависимостей). Должен наследовать `DiComponentInterface` (для того что бы родительская фича могда достать то что ей нужно из компонента). Должен включать в аннотации `@Component dependencies = [FactoryDependencies::class]`.
- `FactoryDependencies` - Зависимости реализации которых предоставляются текущему даггер-компоненту через аргумент фабрики при его создании. `DiComponent` должен включать в аннотации `@Component (dependencies = [FactoryDependencies::class])`
- `ApplicationScopeDependencies` - Зависимости реализации которых текущий даггер-компонент может достать из `ApplicationScopeApiHolder`. `DiComponent` должен наследовать `ApplicationScopeDependencies`, для того что бы уметь предостаавлять эти зависимости классам текущего модуля. То как текущий компонент получает реализации этих зависимостей описано в даггер-модуле, помеченном анатацией `@Doc.ApplicationScopeDependenciesDiModule.
- `DiComponentInterface` - Содержит сущности создающиеся внутри компонента и реализации которых родительская фича может достать из текущего даггер-компонента. `DiComponent` должен наследовать `DiComponentInterface`, что бы через его методы снаружи можно было вынуть нужные реализации.
