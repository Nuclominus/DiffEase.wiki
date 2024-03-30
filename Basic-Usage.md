Full example of base adapter implementation you can find [here](https://github.com/Nuclominus/DiffEase/tree/master/sample/src/main/java/com/nuclominus/diffease/sample/screen/simple) in sample app

Here's a short example of how you can use **DiffEase** to create a simple recycler view adapter with one type model:

### First step
Implement adapter with specifying the data type and the supported data type.
To support multiple cell types, we specify not an explicit viewholder type, but a generic one. 
```kotlin
/**
 * Adapter implementation
 */
class SimpleDiffAdapter() : DiffEaseAdapter<MultiMock, BaseViewHolder<MultiMock>>() {
    ...
}
```

### Second step
In the adapter you can/should change the default implementation of the diff callback

```kotlin
// override default implementation
override fun <TInput : MultiMock> getDiffCallback(
        oldItems: List<MultiMock>,
        newItems: List<TInput>
    ): DiffResultCallback<MultiMock, TInput> = baseDiffCallback(oldItems, newItems)
```

### Third step
Update adapter

```kotlin
vm.data.observe(viewLifecycleOwner) { data ->
     adapter.update(data, true) // with detecting moves in list
}
```