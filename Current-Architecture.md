## Maven

The code is organized into modules using maven.

## Archive

Each collection of content like rose or pizan or stored in a directory hierarchy.
The server holding the files backs them up to tape automatically.
The directories are shared over NFS.
The files in each collection must be named in certain ways and have certain formats and relationships to each other.

A Java framework with a command line has been written to interact with this content. It checks that various requirements on the content are kept and provides assistance importing new content and performing operations on content. The content can be indexed with lucene in a way required by the website. The content can also be transformed into formats required for inclusion into the website.

The rose and pizan collections use the same file formats.

## Websites

All of our websites are built using GWT. The Rose and Pizan websites share a fair amount of code.

# Rose, Pizan

Functionality and UI are similar. The skins are different. But they have some different pages with different functionality. 

## DLMM

Static website linking to manuscript sites. Also hosts the shared canvas prototype viewer.

## Shared canvas viewer

Based on GWT.

# IIIF endpoint

Implements 1.0 version of IIIF spec.

# Shared canvas endpoint.

Implements the Shared Canvas specification directly using JSON-LD to serialize the RDF. Each request results in metadata being loaded dynmically from a rosa manuscript site and then transformed to shared canvas and serialized to JSON-LD.

# Shared canvas viewer.

Based on GWT and HTML 5.
