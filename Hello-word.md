## Create your first module

Create a new folder in modules folder. The folder naming must follows this rules: namespace.modulename. 
Exampl: `PigeonCms.HelloWorld`

Create module descriptor `install.xml`

><?xml version="1.0" encoding="utf-8" ?>
><install 
>    installerVersion="1.0.0"
>    type="module" 
>    version="1.0.0" 
>    core="true"
>    namespace="PigeonCms"
>    name="HelloWord"
>    author="p-ice"
>    creationDate="2013-01-28"
>    copyright="Copyright(C) 2013 Your company Inc."
>    license=""
>    authorEmail="info@yourdomain.com"
>    authorUrl="www.website.com"
>    title="$ModuleTitle"
>    description="$ModuleDescription"
>    templateBlockName="Mainbody">
>    <params>
>		<param name="YourName" type="text" default="Barry White" label="Your name" description="type your name" />
>		<param name="Gender" cssClass="" cssStyle="" type="combo" default="female" label="Gender" description="">
>			<option value="not set" label="Not set"></option>
>			<option value="male" label="Male"></option>
>			<option value="female" label="Female"></option>
>		</param>
>		<param name="Age" type="text" default="0" label="Your age" description="" />
>    </params>
></install> 
