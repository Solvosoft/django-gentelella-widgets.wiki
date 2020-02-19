## Select with add botton

This widget helps you to add items in the select, you could use like this

Works for:

* SelectWithAdd
* SelectMultipleAdd

**Important:**   Permissions needs to be checked on view 

1. Create a creation view 

```
def add_view_select(request):
    if request.method == 'POST':
        # return JsonResponse({'ok': True, 'id': '', 'text': '' })
        return JsonResponse({'ok': False,
                             'title': "Esto no dice nada",
                             'message': 'Esto es un errror'})
    data = {
        'ok':  True,
        'title': 'Formulario de ejemplo',
        'message': """
        <form method="post" action="/add_view_select">
            <textarea name="description" > </textarea>
            <input type="text" name="name" />
            <select name="bingo">
               <option value="Nada">Nada</option><option value="otro">Otro</option>
            </select>
        </form>
        """
    }
    return JsonResponse(data)

```

Same view has to process the GET (show the form) and POST (save de instance)

2. Register de widget passing the url in forms 

```
    your_multiple = forms.ChoiceField(choices=(), widget=genwidgets.SelectWithAdd(
        attrs={'add_url': reverse_lazy('add_view_select')}))
```
