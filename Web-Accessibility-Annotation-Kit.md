![Cover image of the CVS Health Web Accessibility Annotation Kit](https://github.com/cvs-health/annotations/assets/82847291/91e6a160-acb0-40ba-8e48-6512254d77b6)

**Accessibility annotations help capture design intent that cannot be conveyed through visual design alone.** This tool can help prevent many accessibility issues before your designs are built. After nearly two years testing and refining this annotation kit, 65 design teams across CVS Health have used it to make 150,000+ annotations within 1,100+ design files. 

However, like any tool, it can also create more issues when used improperly. It’s best used by those with existing knowledge about WCAG, WAI-ARIA, form semantics, focus order, and other accessibility topics. In the future, we intend to add some learning materials for those who are new to accessibility.

**Important Note:** This kit is made specifically for **web** experiences. It can create issues when used on designs for mobile platforms. We have developed a separate annotation kit for iOS which will be published _soon_.

## Download the kit
* [Figma Community: Web Accessibility Annotation Kit](https://www.figma.com/@cvshealth) by CVS Health® Inclusive Design - UPDATE THIS

## Resources
* [Medium: Announcing a new Web Accessibility Annotation Kit](https://medium.com/cvs-health-tech-blog/announcing-a-new-web-accessibility-annotation-kit-from-inclusive-design-607bc23ba419?source=friends_link&sk=58ff2afc99074182f37e445d4b59cf6a)
* [Medium: Behind the scenes of creating a new Web Accessibility Annotation Kit](https://medium.com/cvs-ealth-tech-blog/behind-the-scenes-of-creating-a-new-web-accessibility-annotation-kit-1834815544d3?source=friends_link&sk=18440291b6812c5516e54df8d4bd70fd)
* [Follow CVS Health on the Figma Community](https://www.figma.com/@cvshealth)

## What's in the kit
Included in this kit are components for the following types of accessibility annotations:
* **Button** - Interactive elements that perform an action such as submitting a form or opening a dialog.
* **Heading** - Semantic levels within a page’s section hierarchy.
* **Image** - Describe informative or mark decorative images.
* **Landmark** - An important section of a page.
* **Link** - Interactive elements that navigate to web pages, files, or anything that changes a URL.
* **Input** - Fields and controls for forms to accept data from users.
* **Focus Order** - A sequential order of focusable components that preserves meaning and operability.
* **Reading Order** - The sequential order in which assistive technology will read content.
* **Note** - Any details that don’t fit into the other annotation categories.
* **Utilities** - Several references to aid in the developer experience.

### Anatomy
Each type has its own color, icon, text label, outline, and shadow. These signifiers help to identify and differentiate them from one another as well as the designs they overlay.

<img src="https://github.com/cvs-health/annotations/assets/82847291/7a022acc-0452-4f43-a6fc-bbbcf50e51d4" alt="Diagram of an annotation stamp showing a distinct icon, label, outline, shadow, number, and pin" width="640">

### Stamp formats
Since the word “annotations” may refer to the individual components as well as the documentation itself, we use the word “stamp” to refer to the different types of components.

**Pin Stamps** point to parts of a design that are above, below, left, right, or center (no pin). This orientation can be set using the “Stamp position” component property.

<img src="https://github.com/cvs-health/annotations/assets/82847291/2b265123-b5a9-4d39-9274-b7c7ee47e1c2" alt="" width="640">

**Lasso Stamps** highlight an area of the design. This is useful for outlining landmarks or components such as linked cards. Like Pin Stamps, labels position can be changed to reduce risk of overlapping other stamps or important parts of a design.

<img src="https://github.com/cvs-health/annotations/assets/82847291/e70b5de1-77e0-46fc-896e-3664c45d1dbc" alt="" width="640">

**Details** components are numbered notes in the margins around a design that always correspond to numbers used by Pin or Lasso Stamps. The content of these stamps can include interface behavior, code semantics, ARIA, and so on.

<img src="https://github.com/cvs-health/annotations/assets/82847291/2634d0ff-2add-4d72-a063-1876cbb3a29e" alt="" width="640">

**Stamps with notes** are variants that help with complex use cases. Heading, focus order, and reading order use numbers differently than the other stamps (to communicate a heading level or linear progression). This format preserves that meaning while allowing a Detail component to be associated with it.

<img src="https://github.com/cvs-health/annotations/assets/82847291/bcd93679-94a8-45fe-8935-1a4cb50172ad" alt="" width="640">

## How to use the kit
This kit can be used many different ways. These are the ways we have found to be most helpful and intuitive both to create annotations and to consume them.

### Adding annotations

When a design elements just need a simple identifier, use a Pin or Lasso Stamp to label the element with what it should be. For example, a heading, link, button, or decorative image.

<img src="https://github.com/cvs-health/annotations/assets/82847291/e469f3bc-1ddb-4917-b601-06a389aba899" alt="" width="640">

_Screenshot from Wikipedia.org and shared under a CC BY-SA 4.0 license._

### Adding details
When a design requires more accessibility information than what’s included on the stamp label (e.g. landmarks, inputs, or informative images), activate the number property for the Pin or Lasso stamp and place a Detail component with a matching number in the margins next to the design.

<img src="https://github.com/cvs-health/annotations/assets/82847291/8e594540-b63b-4b9b-a442-1af4a9f09aff" alt="" width="640">

_Screenshot from Wikipedia.org and shared under a CC BY-SA 4.0 license._

### Keeping things legible

Where possible, try to place stamps outside the frame, with the “pin” or “lasso” outline referencing the appropriate design element. With closer proximity to any associated Detail components in the margins, developers can read the annotations quickly without missing any.

<img src="https://github.com/cvs-health/annotations/assets/82847291/336a3985-0b29-4f59-a65e-c42d22b621d2" alt="" width="640">

## Tips and techniques

The best annotation kit is as only as useful as our annotations are legible. Here are some recommended techniques for keeping our documentation easy to read and free of overwhelming clutter.

### Annotating by type

Large features and full pages may contain hundreds of elements to annotate. One strategy to help keep things legible is to clone the page/frame and place only one or two types of annotation on each.

<img src="https://github.com/cvs-health/annotations/assets/82847291/a7e04e18-5ba2-4ed5-b152-6f98cd9f165d" alt="" width="640">

_Screenshot from Wikipedia.org and shared under a CC BY-SA 4.0 license._

There are many navigation and search landmarks in this example, but they can be discerned. If you were to add stamps for every button, link, heading, input, image in this frame, as well as focus order, it would become visually overwhelming and unhelpful.

### Separating complex components

Interface complexity isn’t often distributed equally. When annotating parts of a design that are more complex, there may be excessive overlap between stamps, stamps nested within one another, and more Detail components in the margins than the margins have space for. This can be alleviated by annotating complex patterns in their own frame.

<img src="https://github.com/cvs-health/annotations/assets/82847291/215793e7-beaf-47b6-a708-3ec2ddb727f9" alt="" width="640">

### Annotating only what’s needed

Interface patterns such as navigation menus and definition lists often have repeated elements. If there’s no variation for each repeated element, it may not be necessary to annotate every single one—though it is best to make a note of this shortcut to avoid confusion. 

This may also be the case with designs across viewports. If a responsive design is delivered with mockups based on screen size, the accessibility annotations might be the same for all of them. In this case, you may not need to redundantly annotate each.

## Making the kit your own

This resource was built with organizations in mind. Styles can be easily changed to your preference. We’ve implemented Visual Regression Tests (VRTs) to help ensure that components don’t break and no data is lost when publishing your own library updates.

### Using it as a Figma library

This resource is designed to be [published as a Figma library](https://help.figma.com/hc/en-us/articles/360025508373-Publish-a-library) to provide a single set of annotations for your organization or team. You can then use the kit by [managing the libraries in your design files](https://help.figma.com/hc/en-us/articles/360041051154).

If you are not on a paid Figma plan, you can still use the kit by copying and pasting the components locally into your design file.

All text styles, color styles, and variables have an underscore prefix (e.g. “_Button”) so that these are not published to your organization.  

### Customizing the kit

#### Color, Text, and Effect styles

All the colors and text styles used in this kit are stored locally. You can access local styles for Text, Color, and the drop shadow Effect used for annotation stamps in the right sidebar when nothing is selected, or from the style picker. 

<img src="https://github.com/cvs-health/annotations/assets/82847291/cdb6bff6-cfff-4805-86a5-b49ea621e3d9" alt width="640">

After updating Text, Color, or Effect styles, your changes should be immediately reflected anywhere this kit is used. 

Note: It is highly recommended that you ensure any new colors maintain a 4.5:1 [contrast ratio](https://webaim.org/resources/contrastchecker/) to help ensure everyone using the kit and reading annotations can perceive them.

For more help, visit [create color, text, effect and layout grid styles on Figma.com](https://help.figma.com/hc/en-us/articles/360038746534).

#### Stamp type icons

Unique vector icons are used for each type of annotation and are stored as components on this page. These can be changed in the **Internal library components** frame on the far right side of the **`-- Customize this kit --`** page.

Any updates will be immediately reflected anywhere this kit is used.  

<img src="https://github.com/cvs-health/annotations/assets/82847291/4bf761f1-636b-41d5-adc5-b84cf31fca93" alt width="640">

### Updating components safely

#### How to prevent Annotation Data Loss
If you are publishing this kit as a Figma asset Library, we recommend that any updates you make to the kit components be done carefully. Customizations that are more complex than changing styles or swapping out icons, for example, may affect components in a way that causes data loss.

In other words, when you update a core Stamp or Detail component and publish those changes to the Library itself, it’s possible that any existing annotations which were created using this Kit could lose some of the data you’ve entered. For example, incremented Stamp numbers might be reset, or custom properties in the Detail components might be reset. 

To help prevent this, we’ve created a Visual Regression Testing (VRT) tool for every component in the kit.

<img src="https://github.com/cvs-health/annotations/assets/82847291/7b90f6e8-99b3-4888-920d-99d4420355bb" alt width="640">

#### How to use Visual Regression Testing (VRT)
When making changes to a component, it is highly recommended you use [Figma branching](https://www.figma.com/best-practices/branching-in-figma/). This gives you the ability to compare changes between the main file and the branch. 

The VRTs provide an opportunity for a human review to check that the update will not break an instance already consumed by a team. If the reflection of the VRT is not what you want consumers to receive, you are able to make corrective changes before publishing that update.

**In each VRT:**
* All number proper* ties in VRTs are set to `333`.
* All text properties in VRTs are set to `override override...`
* All boolean properties in VRTs are toggled (not the default value).
* All Pin, Lasso and Detail components have been resized.

When comparing changes during a branch review, if these overrides have been unexpectedly changed between the Before view and Latest view, your changes may break existing annotations in other files.

<img src="https://github.com/cvs-health/annotations/assets/82847291/d22f9a1f-1f84-43ab-aaaf-2ec105262d5d" alt width="640">

## Changelog
* [View release notes](https://github.com/cvs-health/annotations/wiki/Changelog#web-kit-release-notes)


## Roadmap
* [View Web kit roadmap](https://github.com/cvs-health/annotations/discussions/2)


## Credits
This kit is brought to you by the CVS Health® Inclusive Design team.
* [Jan Maarten](https://linkedin.com/in/jmaarten), Sr. Accessibility Designer
* [Daniel Henderson-Ede](https://linkedin.com/in/danhendersonede), Sr. Accessibility Designer
* [Kevin Oliveira](https://linkedin.com/in/kevin-s-oliveira), Sr. Accessibility Designer

***
[Go back to top of page](#start-of-content)