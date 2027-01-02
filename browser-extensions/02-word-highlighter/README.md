# 02. Word Highlighter

Build an extension that highlights your chosen words on a page and can undo every change. It helps a student scan a long text for key terms.

**Time:** about 8–12 hours

Before you start, you should know DOM elements and text nodes (the pieces of the page that hold text), events and message passing between extension parts.

## What to build

- A popup (the small window behind the icon) adds and removes terms, which are saved. Trim them and join repeated spaces. Reject blank terms and repeats, ignoring case.
- A term is plain text, matched ignoring case. The characters just before and after a match must not be letters or digits. A space in a term matches any run of spaces.
- The earliest match wins; at the same start, the longest wins. Matches never overlap or cross from one text node to another.
- Wrap matches in your own marked element. Leave `script`, `style`, `textarea`, `input` and editable areas alone.
- The popup shows a count per term. Added page text is highlighted too.
- An on/off switch removes only your wrappers and rejoins the split text.
- Ask only for `storage`, to keep terms and the switch. The content script matches `http://localhost/*`.

## Sample page

```html
<!doctype html><meta charset="utf-8">
<main>
<h1>Cat care</h1>
<p>A cat naps. Cats purr; the CAT's bowl is full.</p>
<p>Concatenate and bobcat are not pets. A cat-nap is short.</p>
<p>Our black cat sleeps. The blackcat does not.</p>
<p>Split: ca<em>t</em> here, and <a href="#cat">cat</a> there.</p>
<p>Already <mark>marked cat</mark> by the author.</p>
<textarea>cat</textarea>
<div contenteditable="true">my cat</div>
<script>/* cat */</script>
<p>Tags: &lt;b&gt;cat&lt;/b&gt;</p>
</main>
<button id="add">Add line</button>
<script>
add.onclick = () => {
  const p = document.createElement("p");
  p.textContent = "A Black   Cat and a cat.";
  document.querySelector("main").append(p);
};
</script>
```

## Build and check

1. Add `cat` and `black cat`. The counts are 7 and 1. `Cats`, `Concatenate`, `bobcat`, `blackcat` and the split word stay plain. Adding `CAT` or three spaces is rejected. Adding `c.t` shows count 0; remove it.
2. The author's highlight stays, and your wrapper sits inside it. The textarea, editable box and script are unchanged. The Tags line still shows `<b>` as text.
3. Press Add line: counts become 8 and 2. Remove `black cat`: `cat` becomes 10.
4. Switch off and reload the page. In the console, save `document.querySelector("main").innerHTML`. Switch on, then off: the value is identical, and the first paragraph has exactly one child node. Switch on and reload the extension and page: `cat` is still listed and counts 8. The manifest lists only `storage`.

## Hints

- Collect the text nodes first, then change them.
- Your own changes also trigger the observer that watches for new text.
- Split text stays split after a wrapper is removed unless you join it.

## Extra challenge

Give each term its own color and a button that jumps to its next match.
