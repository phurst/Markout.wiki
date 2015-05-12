# Markout

## Rationale

I do a lot of WPF development and quite often want to display formatted text in a WPF TextBlock. 

My formatting needs are generally modest: I'd like to be able to mark text as bold or italic, change it's color and font, and embed hyperlinks. With a hyperlink, I generally want the link, when clicked, to call back into my code so I can launch the appropriate web page or do some other action in the WPF app. 

The TextBlock control has a property called Inline which allows it display formatted text. If used at all, this is normally set by composing a set of Inlines directly in XAML which is hard-to-do for the non-technical users I expect to create the content. On the other hand most users are pretty comfortable with a simple text markup system. So **Markout** allows one to mark up text with a simple syntax and render the result into a set of Inlines that can be assigned to the TextBlock Inlines property.

Most markup systems render to HTML. I was unable to find one that could render to Inlines. Nor could I find a markup system with and apparently clean separation between the parsing and the rendering steps. **Markout** provides such a separation and thus could, with the addition of new rendering engines, output HTML, or any other text-oriented display.

# Getting Started

See the Output.Inlines.Sample project for a minimal WPF application that illustrates the basic use of **Markout**.

**Markout** is available as a set of NuGet packages. Just search for Markout on https://www.nuget.org/

# More Information

The README.md file has a description of the currently supported markup tag syntax and of the general organization of the program.

