# Example 6 - Automatic nested numbering
With a couple lines of CSS code, we can get a list of categories with automatic nested numbering (sub-numbering for child categories) such as this:

cat1
cat1_1
cat1_1_1
cat1_1_2
cat1_1_2_1
cat1_2
cat2
cat2_1
The CSS:
```
ol.subcount, ol.subcount ol { counter-reset: item; }
ol.subcount li {
	display: block;
	margin: 0;
	padding: 0;
	font-weight: bold;
}
ol.subcount li ol li {
	display: block;
	margin-left: 25px;
}
ol.subcount li:before {
	content: counters(item, ".") ") ";
	counter-increment: item;
}
```
The plugin code:
```
{exp:gwcode_categories channel="example" list_type="ol" class="subcount"}
	<span style="font-weight: normal;">{cat_name}</span>
{/exp:gwcode_categories}
```