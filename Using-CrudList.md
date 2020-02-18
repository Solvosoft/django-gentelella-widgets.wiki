This widget is integrate with Django Rest Framework.

You need to create an API like this:

```
from rest_framework.response import Response
from rest_framework.views import APIView
from rest_framework import status

class MyView(APIView):
   def post(self, request, format=None):
        serializer = MyCreateSerializer(data=request.data)
        if serializer.is_valid():
            instance = serializer.save()
            serializer = MyListSerializer(Myobject.objects.all(), many=True)
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

   def delete(self, request, format=None):
        del_items = request.data.getlist('delitems[]', [])
        Mymodel.objects.filter(pk__in=del_items).delete()
        serializer = MyListSerializer(Mymodel.objects.all(), many=True)
        return Response(serializer.data, status=status.HTTP_200_OK)
```

Of course you need to register your view in urls.

### Important considerations 

Only 2 fields needs to be returned and names are important, if you don't have a field on model with the specific name you can do something like this

```
class MyListSerializer(serializers.ModelSerializer):
    name = serializers.SerializerMethodField('get_tipo_name')

    def get_tipo_name(self, obj):
        return str(obj.tipo)

    class Meta:
        model = MyModle
        fields = ['id', 'name']
```

## Template considerations 

You can include the tempate where you want, but take in consideration that this build a form so you will try to include out of others forms.

>  {% include 'gentelella/blocks/crud_list.html' %}

You also can include template like this 

>  {% include 'gentelella/blocks/crud_list.html' with title="Tipo de agresión" form=my_form %}


The template context is 

* **object_list_gencrud**   is a list of objects like [ {pk: '' , name: ''} ]
* **form**  The form you need to render (use form.as_horizontal )
* **gencrud_delete_url**  url to delete objects
* **gencrud_form_url**   url to create objects
* **title**   Cart title
