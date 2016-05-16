# Introduction
## Why Workflows?
There are 3 cores valuables properties to why using Workflow Foundation in .Net application.

1. **Customizable business processes** can be designed by business users that are not comfortable with development. This is best for non-developers, business analysts or support officers.
   * Re-hosting workflow designer in your own application allow your users to customize their own business processes with a very similar experience as developer experience in Visual Studio.
   * Developers create business specific activities and these activities appear in the designer.
   * Business user can model and customize business processes dragging & dropping common and specific activities on a flow chart.
2. **Coordination of long-running work.**
   * Workflows are great for kind of modeling with discontinued processes when you must stop some amount of time waiting for human input to be completed like an approval for instance.
   * The business process can be saved before stopped, then wake-up to complete some work and the stopped again and so on … until the whole process is over.
   * Workflow Foundation will coordinate all these processes and ensure persistence. 
3. **Transparency.**
    * Designing workflows is a declarative work and in fact the entire process is a blob of XML that can be injected in the runtime.
    * This allow dynamic programs that don’t need to be recompiled when users have new processes or when they want the change the requirement of an existing one. They just have to go on the designer, change the process and just publish a new version of their process. 
    * As the XML (XAML) is wrapped into designer, it is very easy to understand the business processes without reading lines of code.
    * Workflow Foundation framework offer tracking possibilities. It produce tracking data informing about running activities. It is very easy to map those tracking data with the process to know for example where I am in my process or to keep track of what activities were performed.
