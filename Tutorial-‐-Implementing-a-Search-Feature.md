
After reading our [Project Overview](https://github.com/SCE-Development/spartan-compass/wiki/Project-Overview), you might still be confused about how all these pieces fit together. On this page, we're going to walk through implementing a new feature completely, from frontend to backend, using most parts of the stack.

Before starting this tutorial
- [ ] You've read through our [Project Overview](https://github.com/SCE-Development/spartan-compass/wiki/Project-Overview/)
- [ ] You've completed the [Dessert Problem](https://docs.google.com/document/d/1nMpUCihzsTXyMMUmo78Ow7qF211FAXp8hRd2fA04SwI/edit#heading=h.ozn6ffpbdybq) for Clark 
- this isn't mandatory, but I highly recommend doing this first since it has a more traditional setup with a completely separate frontend and backend, making it easier to understand the data flow; in Nextjs, you hop between the frontend and backend code a lot since it's a metaframework
- [ ] The project is cloned and set up on your computer (see the "Getting Started" wiki [page](https://github.com/SCE-Development/spartan-compass/wiki/Getting-Started))

## The Feature
The feature we'll be implementing is a Course Search feature, which will let users choose a subject and a class number and get a list of all the professors that teach that class.

After reading our [Project Overview](https://github.com/SCE-Development/spartan-compass/wiki/Project-Overview), you might still be confused about how all these pieces fit together. On this page, we're going to walk through implementing a new feature completely, from frontend to backend, using most parts of the stack.

## Repo Layout/Overview

In the root directory of our project, you will find a `src` directory, where the source code of our web app resides. This is where we'll be spending most of our time.

- Under the `src` directory, we have 3 directories: `app`, `components`, and `lib`.

### Lib Directory

- The `lib` directory is where we place utility functions, helper modules, and other reusable code that is not directly related to a specific route or component.
- This directory may contain modules for database access, API utilities, or general helper functions that can be imported across the project to simplify and standardize code.
- For example under `lib/db/schema.ts` will contain our database schema for our app.

### Components Directory

- The `components` directory is where we store reusable UI components that can be shared across different pages and features of our application. These components can include buttons, modals, form inputs, and more.
- We use `shadcn` to install and manage common components. For example, to add a button component, you can run:

You can find more components at [shadcn UI components](https://ui.shadcn.com/docs/components/accordion).

```sh
bunx shadcn@latest add button
```

### App Directory

- The `app` directory is where we define the routes of our project. Since Nextjs uses file-based routing, our routes are determined by the file structure within this directory.

- You can think of routes as different pages or views in your application.

- For example, when we visit `https://sce.sjsu.edu/`, this is the root route.

- This corresponds to the root of our `app` directory. The `page.tsx` and `layout.tsx` files in the root of the `app` directory handle this root route.

- If we navigate to `https://sce.sjsu.edu/about`, this would be the `/about` route.

- To replicate this in Nextjs, we would create a directory under the `app` directory named `about`, and out page.tsx and layout.tsx in that directory would be responsible for rendering the content for the `/about` route.

To learn more about this, I highly recommend reading through the Nextjs [project structure docs](https://nextjs.org/docs/getting-started/project-structure), which also explain other reserved file names like `head.tsx`, `loading.tsx`, and `error.tsx` and their specific purposes in Next.js projects

# Starting the implementation
Now that we understand the layout of the repo, we can start implementing the search feature.

First, let's switch to the `tutorial-start` branch, which will have a stripped down version of our repo.

```sh
git checkout tutorial-start
```

> [!NOTE]
> Don't commit any of your code to this branch, keep all your changes local and discard them at the end

> [!TIP]
> If you're having trouble at any part of this, feel free to reference the completed code [here](https://github.com/SCE-Development/spartan-compass/tree/tutorial-dont-merge/)

We're going to begin with the database schema, then move on to the frontend, and finally tackle the backend. This approach allows us to define the data structure first, which will guide the development of the user interface and the API endpoints.

## Database
For our complete database implementation, we need to
- Define our schema
- Generate and push our migrations
- Seed our database

> [!NOTE]
> You probably won't have to a do any of this database setup yourself when implementing any features since it'll all be done already, but it's good to learn

### Designing the Database Schema
First, let's design the schema for our courses. In this tutorial, we'll keep it simple and focus on two tables: the professors table and the courses table.

When thinking about the structure, it's important to consider the relationships between the entities. In this case, we know that a professor can teach multiple courses, and the same course can be taught by multiple professors. This is a classic example of a many-to-many relationship.

To represent this relationship in our schema, we'll need three tables:

- The `professors` table will store information about individual professors, such as their name and department.
- The `courses` table will contain details about each course, including the subject, course number, and an optional description.
- A join table, which we'll call `professors_courses`, will establish the many-to-many relationship between professors and courses. This table will have two columns: `professorId and courseId`, which will reference the primary keys of the `professors` and `courses` tables, respectively.

Here's a visual representation of the schema

![diagram-export-3-11-2024-6_45_12-PM](https://github.com/SCE-Development/spartan-compass/assets/116788218/8915acd1-6ca5-414e-aab1-1a1144bfffb9)

As you can see, the `professors_courses` table acts as a bridge between the `professors` and `courses` tables, allowing us to associate multiple professors with multiple courses.

Now, to implement this into our code, we'll define our schema to model this

```ts
// src/lib/db/schema.ts
import { pgTable, serial, text, integer, primaryKey } from 'drizzle-orm/pg-core';
import { relations } from 'drizzle-orm';

// Define the `professors` table with id, name, and department columns.
// - `id` is a serial column used as the primary key.
// - `name` and `department` are text columns that cannot be null.
export const professorsTable = pgTable('professors', {
  id: serial('id').primaryKey(),
  name: text('name').notNull(),
  department: text('department').notNull()
});

// Define the `courses` table with id, subject, courseNumber, and an optional description.
// - `id` is a serial column and primary key.
// - `subject` and `courseNumber` are text columns that cannot be null.
// - `description` is an optional text column.
export const coursesTable = pgTable('courses', {
  id: serial('id').primaryKey(),
  title: text('title').notNull(),
  subject: text('subject').notNull(),
  courseNumber: integer('course_number').notNull(),
  description: text('description')
});

// Define a join table `professors_courses` to establish a many-to-many relationship
// between `professors` and `courses` through `professorId` and `courseId`.
// Both fields reference the primary keys of their respective tables and cannot be null.
// The combination of `professorId` and `courseId` is used as a composite primary key for this table.
export const professorsCoursesTable = pgTable(
  'professors_courses',
  {
  professorId: integer('professor_id')
      .notNull()
      .references(() => professorsTable.id), // Reference professor's id
    courseId: integer('course_id')
      .notNull()
      .references(() => coursesTable.id) // Reference course's id
	},
  (table) => ({
    pk: primaryKey({ columns: [table.professorId, table.courseId] }) // Composite primary key
  })
);

// Define relationships for the join table. This part of the code specifies
// how records in the `professors_courses` table are related to records in the
// `professors` and `courses` tables, facilitating easier data retrieval and manipulation.
export const professorsCoursesRelations = relations(professorsCoursesTable, ({ one }) => ({
  professor: one(professorsTable, {
    fields: [professorsCoursesTable.professorId],
    references: [professorsTable.id]
  }),
  course: one(coursesTable, {
    fields: [professorsCoursesTable.courseId],
    references: [coursesTable.id]
  })
}));
```

### Generating and Applying Migrations

Now that we have our schema defined, we need to apply these changes to our local database using Drizzle Kit's migration system.

First, create a `drizzle.config.ts` file at the root of the project that uses this schema:

```ts
// drizzle.config.ts

import { defineConfig } from "drizzle-kit";
export default defineConfig({
  dialect: "postgresql",
  schema: "./src/lib/db/schema.ts",
  out: "./drizzle",
});
```

Then, generate the migration files by running:

```sh
bunx run db:generate
```

Finally, apply the migrations to your local database:

```sh
bunx run db:migrate
```

This process ensures that your local database schema is in sync with your codebase. With the migrations applied, you're ready to seed the database with some test data.

> [!WARNING]
> When trying to delete migrations, never delete the files themselves as this will mess with drizzle. You should instead run
> ```sh
> bunx run db:drop
> ```

### Seeding the Database

With the database set up, it's time to populate it with placeholder data to simulate a real-world scenario. This process is known as _seeding_.

Create a seeding script `src/lib/db/seed.ts` with the following code:

```ts
import { db } from './db';
import { professorsTable, coursesTable, professorsCoursesTable } from './schema';

const main = async () => {
  try {
    console.log('Seeding database');
    await db.delete(professorsCoursesTable);
    await db.delete(professorsTable);
    await db.delete(coursesTable);

    console.log('Inserting data');
    const professors = [
      { id: 1, name: 'John Smith', department: 'Mathematics' },
      { id: 2, name: 'Jane Doe', department: 'Science' },
      { id: 3, name: 'Bob Johnson', department: 'History' },
      { id: 4, name: 'Alice Williams', department: 'Mathematics' },
      { id: 5, name: 'Charlie Brown', department: 'Science' },
      { id: 6, name: 'David Davis', department: 'History' },
      { id: 7, name: 'Eva Green', department: 'Computer Science' },
      { id: 8, name: 'Michael Brown', department: 'Engineering' }
    ];
    const courses = [
      { id: 1, title: 'Calculus', subject: 'MATH', courseNumber: 106, description: 'An introductory course to calculus' },
      { id: 2, title: 'Biology', subject: 'SCI', courseNumber: 105, description: 'An introductory course to biology' },
      { id: 3, title: 'World War II', subject: 'HIST', courseNumber: 101, description: 'A course about World War II' },
      { id: 4, title: 'Algebra', subject: 'MATH', courseNumber: 102, description: 'An introductory course to algebra' },
      { id: 5, title: 'Chemistry', subject: 'SCI', courseNumber: 113, description: 'An introductory course to chemistry' },
      { id: 6, title: 'World War I', subject: 'HIST', courseNumber: 121, description: 'A course about World War I' },
      { id: 7, title: 'Advanced Calculus', subject: 'MATH', courseNumber: 201, description: 'An advanced course in calculus' },
      { id: 8, title: 'Advanced Biology', subject: 'SCI', courseNumber: 241, description: 'An advanced course in biology' },
      { id: 9, title: 'The Civil War', subject: 'HIST', courseNumber: 220, description: 'A course about The Civil War' },
      { id: 10, title: 'Introduction to Programming', subject: 'COMPSCI', courseNumber: 101, description: 'An introductory course to programming' },
      { id: 11, title: 'Engineering Principles', subject: 'ENG', courseNumber: 102, description: 'Fundamentals of engineering' }
    ];
    const professorsCourses = [
      { professorId: 1, courseId: 1 },
      { professorId: 1, courseId: 4 },
      { professorId: 1, courseId: 7 },
      { professorId: 2, courseId: 2 },
      { professorId: 2, courseId: 5 },
      { professorId: 2, courseId: 8 },
      { professorId: 3, courseId: 3 },
      { professorId: 3, courseId: 6 },
      { professorId: 3, courseId: 9 },
      { professorId: 4, courseId: 1 },
      { professorId: 4, courseId: 4 },
      { professorId: 4, courseId: 7 },
      { professorId: 5, courseId: 2 },
      { professorId: 5, courseId: 5 },
      { professorId: 5, courseId: 8 },
      { professorId: 7, courseId: 10 }, // COMPSCI professor teaching COMPSCI course
      { professorId: 8, courseId: 11 }  // Engineering professor teaching ENG course
    ];

    await db.insert(professorsTable).values(professors);
    await db.insert(coursesTable).values(courses);
    await db.insert(professorsCoursesTable).values(professorsCourses);
    console.log('Database seeded, press Ctrl+C to exit');
  } catch (error) {
    console.error(error);
    throw new Error('Error seeding database');
  }
};

main();
```

This script first deletes all existing data from the tables, then inserts placeholder data into the `professors`, `courses`, and `professorsCoursesTable` tables.

Now run the script using
```sh
bun run db:seed
```

To verify the seeding process, use Drizzle Studio:

```sh
bun run db:studio
```

Visit https://local.drizzle.studio/ to view the tables and their data.

![CleanShot 2024-03-10 at 17 41 11@2x](https://github.com/SCE-Development/spartan-compass/assets/116788218/e29eaef2-ec82-421d-b1e2-5084e5d476aa)

With the seeded data in place, the database setup is complete, and we can move on to implementing the search

# Backend
For this tutorial, we'll be implementing a search on our `/` route. We'll start by creating a page.tsx in our root `app` route. Visit `http://localhost:3000` while your dev server is running to see the changes locally. Whenever you save your files, your browser will hot reload to reflect the changes.

To start, we'll get our data that we need from our database using Drizzle to populate our search inputs.

To start, we'll import shadcn's button and select components. If it asks to override components, say no.

```sh
bunx shadcn@latest add button select
```

Then, in our root `page.tsx`, we'll call our DB to get our course information from the database. Since we're using a server component, we can safely call our database in our page since it will be rendered on the server. I highly recommend reading the [server component](https://nextjs.org/docs/app/building-your-application/rendering/server-components) docs to understand this concept more, but essentially whenever you declare a component as `async`, it'll be rendered on the server, allowing you to write traditionally server-only code within our component.

```ts
import Search from "@/components/search";
import { db } from "@/lib/db";
import { coursesTable } from "@/lib/db/schema";
import { asc } from "drizzle-orm";

// we're separating this into its own function so we can infer the type to use in our Search component
const getCourses = async () => {
  return db
    .select({
      id: coursesTable.id,
      title: coursesTable.title,
      subject: coursesTable.subject,
      courseNumber: coursesTable.courseNumber,
    })
    .from(coursesTable)
    .orderBy(asc(coursesTable.subject));
};

export type CourseResult = Awaited<ReturnType<typeof getCourses>>[number];

export default async function Home() {
  const result = await getCourses();

  return null;
}
```

We'll then create a `Search` component that we want to display on our homepage. We want our component to have one select box for the course subject along with one select box for our course numbers which gets populated based on which course subject they choose, along with a search button on the right.

```ts
// src/components/search.tsx

"use client"; // since components in next are server components by default, we need to mark this component to be a client component (since we have user-interactive hooks like useState)

import { useState, useMemo, useCallback } from "react";
import { CourseResult } from "@/app/page";
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";
import { Button } from "@/components/ui/button";
import { useRouter } from "next/navigation";

export default function Search({ result }: { result: CourseResult[] }) { // we use our inferred type from our root `page.tsx`
  const [selectedSubject, setSelectedSubject] = useState<string>("");
  const [selectedCourseNumber, setSelectedCourseNumber] = useState<
    number | null
  >(null);

  // show only the unique subjects
  const subjects = useMemo(() => {
    return Array.from(new Set(result.map((course) => course.subject)));
  }, [result]);

  // show only the course numbers that correspond with our selected course subject
  const courseNumbers = useMemo(() => {
    return Array.from(
      new Set(
        result
          .filter(
            (course) => !selectedSubject || course.subject === selectedSubject
          )
          .map((course) => course.courseNumber)
      )
    );
  }, [result, selectedSubject]);

  const handleSubjectChange = useCallback((value: string) => {
    setSelectedSubject(value);
    setSelectedCourseNumber(null);
  }, []);

  const handleSubmit = useCallback(() => {
    // to handle our search, we'll redirect to the course page with the corresponding id. on our course page, we'll fetch the data we need
    if (selectedSubject && selectedCourseNumber) {
      const selectedCourse = result.find(
        (course) =>
          course.subject === selectedSubject &&
          course.courseNumber === selectedCourseNumber
      );
      if (selectedCourse) {
        router.push(`/courses/${selectedCourse.id}`);
      }
    }
  }, [selectedSubject, selectedCourseNumber, result, router]);

  return (
    <div className="container mx-auto h-screen flex items-center justify-center">
      <div className="flex flex-row items-center space-x-4">
        <Select onValueChange={handleSubjectChange}>
          <SelectTrigger className="w-[200px]">
            <SelectValue placeholder="Select a subject" />
          </SelectTrigger>
          <SelectContent>
            <SelectGroup>
              <SelectLabel>Subjects</SelectLabel>
              {subjects.map((subject) => (
                <SelectItem key={subject} value={subject}>
                  {subject}
                </SelectItem>
              ))}
            </SelectGroup>
          </SelectContent>
        </Select>

        <Select
          onValueChange={(value) => setSelectedCourseNumber(Number(value))}
          disabled={!selectedSubject}
          value={selectedCourseNumber?.toString() || ""}
        >
          <SelectTrigger className="w-[200px]">
            <SelectValue placeholder="Select a course number" />
          </SelectTrigger>
          <SelectContent>
            <SelectGroup>
              <SelectLabel>Course Numbers</SelectLabel>
              {courseNumbers.map((number) => (
                <SelectItem key={number} value={number.toString()}>
                  {number}
                </SelectItem>
              ))}
            </SelectGroup>
          </SelectContent>
        </Select>

        <Button
          onClick={handleSubmit}
          disabled={!selectedSubject || !selectedCourseNumber}
        >
          Submit
        </Button>
      </div>
    </div>
  );
}
```

Now, we can import this component and pass it our result in our root `page.tsx`

```ts
export default async function Home() {
  const result = await getCourses();

  return <Search result={result} />;
}
```

Now that we have our search implemented, we'll create [dynamic route](https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes) for our courses to show information for the course that corresponds to the id. For now we'll just show the information fetched from our db.

```tsx
// src/app/courses/[id]/page.tsx

import { db } from "@/lib/db";
import { coursesTable } from "@/lib/db/schema";
import { eq } from "drizzle-orm";

export default async function CoursePage({
  params,
}: {
  params: { id: string };
}) {
  const result = await db
    .select()
    .from(coursesTable)
    .where(eq(coursesTable.id, Number(params.id)));
  return <pre>{JSON.stringify(result, null, 2)}</pre>;
}
```

Now when you search a course, it should throw a redirect to that courses id, and show us all the information from our database corresponding to that course.