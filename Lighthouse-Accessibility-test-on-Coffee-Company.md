# Coffee Company
> *Coffee company is the place to <ins>study</ins>, <ins>chat</ins>, <ins>relax</ins> and buy coffee, tea, matcha and more.*

## Lighthouse test on Accessibility
Their website scores low on accessibility test on Desktop. The score is *52* 🫢 😱.    
There are six things that the website lacks under **Name and Labels**, **Best Practices** and **Contrast.**:
- Name and Labels:
  - Image elements do not have `alt=" "` attributes,
  - Form elements do not have associated labels,
  - Links do not have a discernible name.
- Best Practices:
  - `user-scalable="no"` is used in the `<meta name="viewport">` element or the `maximum-scale` attribute is less than 5.
- Contrast:
  - Background and foreground colors do not have sufficient contrast ratio.
- Internationalization and localization:
  - `<html>` element does not have a `lang` attribute.  

> I am are working from bottom to top (least to most) in my explanation.

### Internationalization and localization
First things first, let's cross what isn't necessarily important:  
***Internationalization and localization***.   
If the website is a local company that doesn't need to change language then it isn't necessary.   
**Though**, it would be a bit awkward if the language couldn't change if foreigners can't exactly read more about the company itself.

### Contrast
Next, the ***Contrast***. Luckily this one is easy too. The failing elements on the sufficient contrast ratio are the buttons (`span` and on `a` link) on the home page. The background (the images) aren't filtered on (`brightness`) on a slight darker shade which could've given a better contrast ratio.

### Best Practices
In ***Best Practices***, Coffee Company has disabled the ability to zoom by using `user-scalable="no"` in the `<meta name="viewport">` element or by setting the `maximum-scale` attribute to less than 5.  
This means that if you try to zoom in on the page (using Ctrl + on Windows or Command + on Mac), it will not work.  
As a result, users with visual impairments may find it difficult to read or navigate the content.

### Names and Labels
Last and not least, ***Names and Labels***. Here are three things that lacks:

#### Image elements do not have `alt=" "` attributes
The images on the home page lacks an alt attribute. This is not convenient for screen readers for people with visual or physical impairment because you won't be able to tab or navigate with your keyboard and screen readers. 

####  Form elements do not have associated labels
Lighthouse shows that there is one failing input element (it could be for more) but it shows that it lacks a `<label>` to show its purpose. This means that users with visual impairment won't be able to get a screenreader out of this. Though if no reason for label, then at least a aria labelled could be around the input element. 