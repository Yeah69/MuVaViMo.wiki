## Intention #

Representing tree-like Model-sided structures at the ViewModel-side.

## Motivation #

Let's assume that we have a Directory Model, a directory has subdirectories. So in Directory there would be an ObservableCollection<Directory>. In the old way you would have a ObservableCollection<DirectoryViewModel> in the DirectoryViewModel, if you would want it to show it in a TreeView, because HierarchicalDataTemplates require a ItemsSource. This means that you would have to subscribe to the CollectionChanged event and react to it, if you need to keep the ViewModels in sync with the Models. But you would need to write it all yourself.

I have done the old way before and that is the reason why I started the MuVaViMo project. If you have several tree-like classes on Model-side, than the old way feels tedious, repetitive...

[I must go! My people need me! Stay tuned, to be continued...]