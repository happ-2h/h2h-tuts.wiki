# Writing Your Own Tutorial

All data is found in `/assets/data/`

## Setup

Tutorial chapters are found in `/assets/data/chapters/[name of your tutorial]/`

Conventionally, the file name for a chapter is: `[tutorial name]_ch[chapter number].tsx`

For the remainder of the wiki, the name of our tutorial will be `mytut`.

```typescript
/*
  Minimal example for mytut chapter 0
  File: mytut_ch0.tsx
 */
import { ChapterObject } from "@/types";

const mytut_ch0: ChapterObject = {
  id: "mytut_ch0",
  content: [
    { type: "header", content: "Main header of the chapter" }
  ]
};

export default mytut_ch0;
```
see [Writing Views](#writing-views) for a guide to writing actual content.

When the basic template is complete, you must add the new chapter to `/assets/data/chapters/[name of your tutorial]/chapters.tsx`.

This acts as the table of contents for the specific tutorial.

```typescript
// Example chapters.tsx template
import mytut_ch0 from "./mytut_ch0"
import mytut_ch1 from "./mytut_ch1"
/* Imports for other chapters ... */

import { BookChapterMap } from "@/types"

const chapters: BookChapterMap = {
  "toc_mytut_ch0": mytut_ch0, // toc = table of contents
  "toc_mytut_ch1": mytut_ch1, // toc = table of contents
  /* Imports for other chapters */
};

export default chapters;
```

Then, add the tutorial's chapters.tsx to the global chapters.tsx found in `assets/data/chapters/chapters.tsx`.

This is used for routing.

```typescript
// Rename the import for clarity
import { default as mytutchapters } from "./mytut/chapters";
import { BookChapterMap }           from "@/types";

type ChaptersMap = {
  [key: string]: BookChapterMap;
}

const chapters: ChaptersMap = {
  "mytut": mytutchapters
};

export default chapters;
```

## Table of Contents View

To add Pressable chapters after selecting a tutorial on the home page, create a file for your tutorial in `assets/data/tableOfContents`.

```typescript
/*
  File: mytut.tsx
 */
import { BookTableOfContents } from "@/types";

const toc_mytut: BookTableOfContents[] = [
  {
    id: "toc_mytut_ch0",
    title: "Chapter 0",
    desc: "Environment Setup"
  },
  {
    id: "toc_mytut_ch1",
    title: "Chapter 1",
    desc: "Basics"
  },
  /* Other chapters */
];

export default toc_mytut;
```

Then add your new object to the global table of contents (`assets/data/tableOfContents.tsx`).

This is used to bring up table of contents after selecting a tutorial at the home page.

```typescript
import toc_mytut              from "./cpp";
import { TableOfContentsMap } from "@/types";

const tableOfContents: TableOfContentsMap = {
  "mytut": toc_mytut
};

export default tableOfContents;
```

### Tutorial Home Page Covers

Image covers are found in `assets/data/imgs/book_covers/`

Naming convention is `cover_[tutorial name].png`.

Tutorial cover objects are found in `assets/data/bookCovers.tsx`.

This is found on the home page.

```typescript
import { BookCover } from "@/types";

const bookCovers: BookCover[] = [
  {
    id: "mytut",
    title: "My Tutorial",
    desc: "Beginners guide",
    img: require("assets/imgs/book_covers/cover_mytut.png"),
    icon: ["icon-name", "light mode color", "dark mode color"],
    status: [
      /*
        UNIMPLEMENTED
        "RED"    = behind or error found
        "YELLOW" = updated content (unstable/unmerged release)
        "GREEN"  = updated content (stable release)
       */
    ]
  }
];

export const defaultImage = require("@assets/imgs/book_covers/cover_noImage.png");

export default bookCovers;
```

## Writing Views

Views must be in `assets/data/chapters/[your tutorial name]/[your tutorial name]_ch[chapter number].tsx` inside the `content` array.

### Format

```typescript
{
  type: "view",
  title: "View block title/header. Similar to h1 in HTML.",
  content: []
},
/* Other views */
```

The content array contains objects of other components

```typescript
{
  type: "text"
  content: "Basic paragraph. similar to p in HTML."
},
{
  type: "subheading",
  content: "A smaller header. Similar to h3 in HTML."
},
{
  type: "good",
  kind: "Title for the recommended/good practice section",
  content: "Bright green section for telling users something is good/conventional"
},
{
  type: "error",
  kind: "Title for the error/not recommended section.",
  content: "Bright red section for telling users something is bad/error prone/unconventional."
},
{
  type: "code",
  content: "Source code. Parsed with PrismJS (configurations are based on this library). Languages can be specified in the .babelrc file. Syntax highlighting is found in src/constants/Colors.tsx > CodeTheme object."
}
```
