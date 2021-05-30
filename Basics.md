The best way to learn how to create a XYML document is to follow examples. It helps if you have had experience with YAML in the past.

Lets start with a simple scenario. There is a person named Jim, whose birth date is March 19th. In XYML, it would look like this:

```XYML
person:
	name: "Jim"
	birthDate: "03-19"
```
The first base tag is `person:` because Jim is a person. The next tag, `name:`, is indented one tab (indention must always be tabs), so it is a sub-value of person. In this case, `name` is set to `"Jim"` since that is the person's name. Next is `birthDate:` which is also indented, meaning it is also a sub-value of person. Again, set to `"03-19"` because that is Jim's birth date.

Now let's take a look at attributes. Attributes are like the metadata of values. Let's assume that the computer created Jim's entry on September 13th, 2019. To indicate this, we can add the created attribute to `person:`:

```XYML
person:
	name: "Jim"
	birthDate: "03-19"
	+ created: "2019-09-13"
```

As you can see, attributes are much like values except with a `+` (plus) at the beginning. Attributes can be added to any tag, even ones that only contain simples values like strings, booleans, or numbers.

```XYML
name: "Jim"
	+ nickname: false
```

As you can see, attributes can contain any value that a regular tag can.

Now let's take a look at a more interesting concept: HTML to XYML conversion. Let's take a look and see how that works out.

This HTML:
```HTML
<html>
	<body>
		<h1>Hello!</h1>
		<p class="content">How are you today?</p>
	</body>
</html>
```
would become this XYML:
```HTML
html:
	body:
		h1: "Hello!"
		p: "How are you today?"
			+ class: "content"
```

As you can see, XYML has the potential to be used in any application that XML can. The benefits of which include smaller file sizes and easier readability.

