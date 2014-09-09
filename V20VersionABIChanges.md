*DRAFT WORK IN PROGRESS*

This page is about changes to the version API. We are in the process of adding/updating this API for PAV20. See the References section at the end for links to mailing list discussions and tickets.

h2. Existing V19 version API

The V19 API provides the following two functions to query the API version (see "portaudio.h":http://portaudio.com/docs/v19-doxydocs/portaudio_8h.html, originally added via "this proposal":http://www.portaudio.com/docs/proposals/018-VersionInformationInterface.html):

<pre><code>
int 	Pa_GetVersion (void)
const char * Pa_GetVersionText (void)
</code></pre>

Note: Pa_GetVersion has so far always returned 1899 and is hence not very useful. The content of Pa_GetVersionText() is not strictly specified and could be changed or improved.

In addition, the following structs contain structVersion fields:

"PaHostApiInfo":http://portaudio.com/docs/v19-doxydocs/structPaHostApiInfo.html
"PaDeviceInfo":http://portaudio.com/docs/v19-doxydocs/structPaDeviceInfo.html
"PaStreamInfo":http://portaudio.com/docs/v19-doxydocs/structPaStreamInfo.html

These structs don't:

"PaHostErrorInfo":http://portaudio.com/docs/v19-doxydocs/structPaHostErrorInfo.html
"PaStreamParameters":http://portaudio.com/docs/v19-doxydocs/structPaStreamParameters.html
"PaStreamCallbackTimeInfo":http://portaudio.com/docs/v19-doxydocs/structPaStreamCallbackTimeInfo.html









h2. Requirements (in no particular order)

* A sane version number system that we use for releases.

why? what is this used for?


* An API for retrieving the version number of the current executing PortAudio

why? what is this used for?


* Compile-time macros for testing the version number

why? what is this used for


* ability to print SVN version number at runtime


h2. Misc Considerations

We need to establish a revision controlled document that describes ABI changes when they are made (ABICHANGES.txt ?)

We need a policy about when ABI changes will be made (major/minor version number increments)





h2. Proposals




h2. Alternatives not taken



h2. Additional dependencies / related changes






h2. References

Improved API library version API
https://www.assembla.com/spaces/portaudio/tickets/173

Remove structVersion field from PaHostApiInfo, PaDeviceInfo and PaStreamInfo 
https://www.assembla.com/spaces/portaudio/tickets/172


[META] ABI/API changes before V19 final release 
https://www.assembla.com/spaces/portaudio/tickets/174

