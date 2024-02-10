# Setup

## Edit `config.edn` and replace (Press [`---`] on the top right toolbar to open [`Settings`])

```text
:default-templates
{:journals "Journal"}
```

   ![image](https://user-images.githubusercontent.com/111847207/235462277-dd42adda-713c-4d21-abb6-5c25e585ab2c.png)
   > Be found around the 20th line.

## Build templates

- Open templates page or any. Execute a **slash command**.

   1. `Create sample for weekdays renderer`
       ```
       {{renderer :Weekdays, Main-Template, Mon&Tue&Wed&Thu&Fri}}
       {{renderer :Weekdays, Weekends-Template, Sat&Sun}}
       ```
   1. `Create sample for each days renderer`
       ```
       {{renderer :Weekdays, Mon-Template, Mon}}
       {{renderer :Weekdays, Tue-Template, Tue}}
       {{renderer :Weekdays, Web-Template, Web}}
       {{renderer :Weekdays, Thu-Template, Thu}}
       {{renderer :Weekdays, Fri-Template, Fri}}
       {{renderer :Weekdays, Sat-Template, Sat}}
       {{renderer :Weekdays, Sun-Template, Sun}}
       ```

   ![image](https://user-images.githubusercontent.com/111847207/235462948-8a18ad6e-c0e1-4839-a7b2-a4b436cfc6b3.png)
   > In the sample, 4 templates be created.

- Demo

  ![image](https://user-images.githubusercontent.com/111847207/235460001-a731d9eb-8b45-4c55-8789-d73e24bb655a.gif)

## Edit Templates

- Contents of templates are free spaces and open to interpretation by you.
  > By right-clicking on the bullet, a context menu will appear, allowing you to select the color and font size.

## Perform check

- As usual, possible to either wait for the date to change or delete the current day's journal.
  > To delete it, right-click on the date title and select `Delete` from the context menu. Make a copy in advance, as current journal page be deleted.

## Change to specific days of the week (Option)

1. Open the page that has templates. Click on the area to the right of `WAITING` labels to edit the renderer.
1. Specify days of week in 3 letters like `Sun` and separate them with an `&`. And possible to select `All`. This is for bundling templates together. `Sun&Mon&Tue&Web&Thu&Fri&Sat`
   1. Sun => Sunday
   2. Mon => Monday
   3. Tue => Tuesday
   4. Wed => Wednesday
   5. Thu => Thursday
   6. Fri => Friday
   7. Sat => Saturday
1. It is possible to replicate renderers, not limited to Main-Template and Weekends-Template. And manually change the names of 4 templates as they are just names of the templates.

   ![image](https://user-images.githubusercontent.com/111847207/235461336-8e7db7bf-a29a-4796-8599-5ecf659b8d67.gif)

- For each weekday

  ```
  {{renderer :Weekdays, TempateName, Mon}}
  {{renderer :Weekdays, TempateName, Tue}}
  {{renderer :Weekdays, TempateName, Web}}
  {{renderer :Weekdays, TempateName, Thu}}
  {{renderer :Weekdays, TempateName, Fri}}
  {{renderer :Weekdays, TempateName, Sat}}
  {{renderer :Weekdays, TempateName, Sun}}
  ```

## Plugin settings

- Options
  1. Weekly sub template
     - On the alert day, when a Main-Template renderer is called, it is possible to switch between main and sub templates for the week.
  1. Holidays-Template
     - On the public holiday, when any template renderer is called, it is possible to switch between main and holidays templates.
  1. Private holiday (or annual leave)
  1. Working-on-Holidays
  > By default, 4 options are turned off.

# Edit templates

## Support [Dynamic Variables](https://mschmidtkorth.github.io/logseq-msk-docs/#/page/dynamic%20variables) (Logseq built-in feature) in templates.
   - Option:
     1. `<% time %>` current time
     1. `<% tomorrow %>` a link for tomorrow journal
     1. `<% 5 days ago %>` a link for journal of 5 days ago
     1. `<% 2 weeks ago %>` a link for journal of 2 weeks ago
     1. `<% 1 month ago %>` a link for journal of 1 month ago