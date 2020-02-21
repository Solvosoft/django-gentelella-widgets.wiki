Django Gentelella Widgets use [MPTT](https://django-mptt.readthedocs.io) for menú widgets and add special modifications of form fields for work with trees.

## Using One select option

```
from djgentelella.forms.forms import CustomForm
from djgentelella.fields.tree import GentelellaTreeNodeChoiceField
from djgentelella.widgets.trees import TreeSelect

class YourForm(CustomForm, forms.Form)
    your_tree = GentelellaTreeNodeChoiceField(queryset =YourModel.objects.all(), 
                   widget=TreeSelect, disable2=True)
```
If you what to customize the css styles you can add some style like


```
<style>
.l2 {
  padding-left: 0.2em;
   color: #1abb9c;
}
</style>
```

Disable2 is a optional parameter that help to disable parent nodes, could be some of this options:
desable1,desable2,desable3,desable4, this include disabled tag on option that are in the level (1,2,3,4) repectively.

 ## Using Multiple select

As Simple select, you can use multiple select field and widget 

```
from djgentelella.forms.forms import CustomForm
from djgentelella.fields.tree import GentelellaTreeNodeMultipleChoiceField
from djgentelella.widgets.trees import TreeSelectMultiple

class YourForm(CustomForm, forms.Form)

    your_tree = GentelellaTreeNodeMultipleChoiceField(queryset =YourModel.objects.all(), 
                   widget=TreeSelectMultiple, disable2=True)
```

## Important note 

This widgets only works with MPTT models fields, this is an example.


```
from mptt.fields import TreeForeignKey
from mptt.models import MPTTModel

class MyModel(MPTTModel):
    name = models.CharField(max_length=50, unique=True)
    parent = TreeForeignKey('self', on_delete=models.CASCADE, null=True, blank=True, related_name='children')
```