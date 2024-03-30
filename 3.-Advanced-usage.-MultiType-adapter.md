Full example of base adapter implementation you can find [here](https://github.com/Nuclominus/DiffEase/tree/master/sample/src/main/java/com/nuclominus/diffease/sample/screen/multiType) in sample app

Main idea of adapter with multiType - hide your models group under single interface(could also in sealed class/interface).

## First Step
Implemente group of models and create single interface for them. It could be also [IModel](https://github.com/Nuclominus/DiffEase/blob/master/lib/src/main/java/com/nuclominus/diffease/base/IModel.kt) that presented in library, if structure of models are so different. Single interface needed for [DiffCallback](https://developer.android.com/reference/androidx/leanback/widget/DiffCallback) and future comparing of adapter items.

## Second step
Create adapter

```kotlin
class SampleMultiTypeAdapter(...) : DiffEaseAdapter<MultiMock, BaseViewHolder<MultiMock>>() {
    // First. Provide source of models viewType
    override fun getItemViewType(position: Int): Int = items[position].viewType

    // Second. Provide viewholders by viewType
    override fun inflate(
        inflater: LayoutInflater,
        viewGroup: ViewGroup?,
        viewType: Int
    ): BaseViewHolder<MultiMock> {
        return when (viewType) {
            MockModel.VIEW_TYPE_SIMPLE_CELL -> <your viewholder>
            MockModel.VIEW_TYPE_ACTION_CELL -> <your viewholder>
            MockModel.VIEW_TYPE_IMAGE_CELL -> <your viewholder>
            else -> throw UnknownViewTypeException(viewType)
        }
    }

    // Third. Provide owm DiffCallback or leave by default
    override fun <TInput : MultiMock> getDiffCallback(
        oldItems: List<MultiMock>,
        newItems: List<TInput>
    ): DiffResultCallback<MultiMock, TInput> = baseDiffCallback(oldItems, newItems)
}
```

## Third step
Provide data source for adapter.

```kotlin
vm.data.observe(viewLifecycleOwner) { data ->
     adapter.update(data, true) // with detecting moves in list
}
```