# DropDownChoice IChoiceRenderer を簡潔に
IChoiceRenderer を指定する DropDownChoice コンストラクタは、
```java
DropDownChoice(final String id, final List<? extends T> choices, final IChoiceRenderer<? super T> renderer)
DropDownChoice(final String id, IModel<T> model, final List<? extends T> choices, final IChoiceRenderer<? super T> renderer)
DropDownChoice(String id, IModel<? extends List<? extends T>> choices, IChoiceRenderer<? super T> renderer)
DropDownChoice(String id, IModel<T> model, IModel<? extends List<? extends T>> choices, IChoiceRenderer<? super T> renderer)
```
よく使用されるのは、
```java
DropDownChoice(final String id, IModel<T> model, final List<? extends T> choices, final IChoiceRenderer<? super T> renderer)
```
この IChoiceRenderer をインナークラスで記述するとなると、、
```java
public class Item implements Serializable{
   public int point;
   public String name;
}
```
```java
new DropDownChoice<Item>("selecter", Model.of(), itemlist, new IChoiceRenderer<Item>(){
   @Override
   public Object getDisplayValue(Item t){
      return t.name;
   }
   @Override
   public String getIdValue(Item t, int index){
      return Integer.toString(t.point);
   }
   @Override
   public Item getObject(String id, IModel<? extends List<? extends Item>> choices){
      return choices.getObject().stream().filter(e->Integer.toString(e.point).equals(id)).findAny().orElse(null);
   }
});
```
これは長くて辛い。

## org.yipuran.wicketcustom.ChoiceRender
ラムダ化 ofメソッドによる IChoiceRenderer インスタンス生成
**of(SerializableFunction<T, String> idfunction, SerializableFunction<T, String> displayfunction, SerializableBiPredicate<T, String> bipredicate)**

```java
new DropDownChoice<Item>("selecter", new Model<>(), itemlist
, ChoiceRender.of(e->Integer.toString(e.point), e->e.name, (t, u)->Integer.toString(t.point).equals(u)));
```

## org.yipuran.wicketcustom.XDropDownChoice
## org.yipuran.wicketcustom.ChoiceValue
HTML optionタグ BODY だけをラムダ記述するために、用意された
 **XDropDownChoice と ChoiceValue**
```java
public final class Item implements ChoiceValue, Serializable{

   public int point;
   public String name;

   /* @see org.yipuran.wicketcustom.ChoiceValue#getOptionValue() */
   @Override
   public String getOptionValue(){
      return Integer.toString(point);
   }
}
```
```java
 new XDropDownChoice<>("selecter", new Model<>(), itemlist, e->e.name);
```

## org.yipuran.wicketcustom.IntegerChoiceRenderer
単純な Integer 値 select タグを設置するために用意した IChoiceRenderer
##### 例）
```HTML
<select wicket:id="idselect">
   <option/>
   <option value="1">1</option>
   <option value="2">2</option>
   <option value="3">3</option>
</select>
```
```java
final DropDownChoice<Integer> idselector = new DropDownChoice<>("idselect", Model.of()
, IntStream.rangeClosed(1, 3).boxed().collect(Collectors.toList()), new IntegerChoiceRenderer());

idselector.setNullValid(true);
queue(idselector);
```
