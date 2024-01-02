<img width="1021" alt="File cover" src="https://github.com/cvs-health/annotations/assets/82847291/74ff9acb-4961-4ab4-bb6f-91563cb07ea1">

**Accessibility annotations help capture design intent that cannot be conveyed through visual design alone.** This tool can help prevent many accessibility issues before your designs are built. However, like any tool, it can also create more issues when used improperly. It’s best used by those with prior knowledge designing accessible mobile apps on iOS.

In the future, we intend to add some learning materials for those who are new to mobile accessibility.

Important Note: This kit is made specifically for iOS experiences, and it is not recommended for Android or Web platform designs. An Android OS Accessibility Annotation Kit is in development. For Web experiences, use our Web Accessibility Annotation Kit.

## Download the kit
[Figma Community: iOS Accessibility Annotation Kit](https://www.figma.com/@cvshealth) by CVS Health® Inclusive Design

## Resources
[Follow CVS Health on the Figma Community](https://www.figma.com/@cvshealth)

## Stamp formats
Since the word “annotations” may refer to the individual components as well as the documentation itself, we use the word “stamp” to refer to the different types of components.

**Pin Stamps** point to parts of a design that are above, below, left, or right. This can be set using the “Stamp position” component property.
![Pin Stamp positions](https://github.com/cvs-health/annotations/assets/82847291/ed52b987-d3f7-41c4-96e1-7b6624a49df5)

***

**Lasso Stamps** highlight an area of the design. This is useful for outlining groups of objects or interactive areas. Like Pin Stamps, labels position can be changed to reduce risk of overlapping other stamps or important parts of a design.
![Lasso stamps](https://github.com/cvs-health/annotations/assets/82847291/41e8f48f-f8bd-430d-83b7-5fb04cd6e12f)

***

**Details components** are numbered annotations in the margins around a design that always correspond to numbers used by Pin or Lasso Stamps. The Details components can include traits, labels, values, hints, actions, and more. Not all components (for example, a single line of text) need annotation details.

Only use the Number property to attach Details to a Voiceover Group Stamp, or a Note. They should never be related to a Structure annotations (Button, Heading, or Title)

![Detail components](https://github.com/cvs-health/annotations/assets/82847291/e414ffd3-313f-416f-b293-59b0daa51b1d)

### Anatomy
Each annotation type has its own color, icon, text label, outline, and shadow. These signifiers help to identify and differentiate them from one
![Anatomy](https://github.com/cvs-health/annotations/assets/82847291/2996e101-4449-4785-be8a-424b257f7e76)
 another as well as the designs they overlay.

### Types of annotations
Included in this kit are annotation components for the following:
![Group 13](https://github.com/cvs-health/annotations/assets/82847291/b6f9f1d5-6760-40c7-ae33-73550ce74f1f)

## “Interactives” and “Informatives”
In this kit, we have split all iOS elements up into two main categories:
* **Interactives** can be activated and will perform a resulting action.
* **Informatives** are inert content that has no action.

This is due to the fundamentally different ways that iOS assistive technologies such as Voice Control and VoiceOver convey the details of interactive and informative elements.
![Screenshot from the home screen of the Apple Fitness® app. The annotations show a high-level difference between the content strategies of Informative vs Interactive annotations. Both Details connect to a VoiceOver Group stamp.](https://github.com/cvs-health/annotations/assets/82847291/9970ed8a-e300-4391-8681-c4c0f08bb276)

***

The following iOS accessibility modifiers are critical for people using assistive technologies to perceive and operate an interface.

* Label A succinct string of text that identifies the element.
* Value A string that contains the current value of the element.
* Hint A succinct string that describes the result of the element’s action.
* Trait Conveys the function or type of element to assistive technologies, which then decide how to present the element to users.
* Custom Actions Provide multiple actions to a single interactive focus target for people using assistive technologies.

To try reduce the learning curve of annotating iOS views, we created templates for Detail components. These consist of the common use cases in iOS, such as Card and Text Fields. These templates are the general name of the components/pattern. Each template my come with predefined modifiers.

### Interactive templates:
* Adjustable
* Button
* Card
* Horizontal Scroll
* Tappable
* Text Field
* Other

### Interactive modifiers:
* Label
* Value
* Hint
* Trait
* Custom Actions

### Informative templates:
Image
Other

### Informative modifiers:
Label
Value

More in depth descriptions of these modifiers, see the “Adding Interactive details” and “Adding Informative details” sections.

When there are no templates that fit your use case, use the “Other details” component which provides no defaults.
