# Pikcells File Format

## What it is for and why we need it

The Pikcells file format is designed to tackle the current problems with web formats. There's a few web formats available but the biggest problem with most of them is that they are just not small enough. gltf is an example of web format that has all the capabilities we require but is just not compact enough.

openctm is an exmaple of a highly compressed format but suffers from slow decompression times with javscript decompressors. It also doesn't have the required support for 3ds max.

To overcome these 2 issues we've created out own format. This version is a modification of the origin json and bin  combination that was used with the original material maker. The idea of this format is to merge that binary file and json into 1 easier to handle file.

The geometry binary is optimised for LZMA compression and algorithms that are based on it (GZIP). have the server deliver content as GZIPPED content removes the need for the slow javascript decompressor while maintaining the small file size for web transfer. By having json surrounding the geometry objects we can easily ass custom changes to the file format depending on what we need to use it for.

## Limitations

The current compressed geometry does not contain normals. This means the normals have to be generated when the file is loaded by the clinet. While this seriously cuts down the file size it does mean time has to be spent by the browser to generate the normals. The normals aren't always what you would like to be as well, since we have to choose between hard and smooth edges we can't have both types of normals on the same piece of geometry at the moment. We choose to use smooth normals, so if you need hard edges you'l have to split vertices at these hard edges so that the normal generation doesn't smooth them away.

## The format

The json container these object properties:

* version - the file version
* root - the base object containing all model data
  * type - the type of THREE.OBJECT3D
  * name - the name of the object
  * position - the relative position of the object
  * rotation - the relative rotation of the object
  * scale - the relative scale of the object
  * geometry - the geometry binary, this needs decoding and processing to THREE.Geometry
  * children - Array of child objects

## Geometry binary

The geometry binary has compression optimisation techniques based on OPENCTM. It employs element interleaving and byte interleaving as well was grid indexing for faces. These techniques are thoroughly document and explain on the OPENCTM docs which can be found here: http://openctm.sourceforge.net/