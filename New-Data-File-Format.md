
# Requirements

* Multiple datatypes per column. The ingested files can have many different datatypes in a single column, and the partition files need to support NULL. 
* Rich metadata. Must have a schema and type information. 
* Should be able to add a query system. This would probably involve a B-tree index. 

# Alternatives

Would like to use HDF5, but it doesn't support multiple datatypes per column. 

# Ideas

The data is always organized in rows. Each cell has a data type, but the type can change from row to row. 

Prefix the row with a bit flag that indicates what the types are. Use the Messagepack types as a model. 

Message pack types: https://github.com/msgpack/msgpack/blob/master/spec.md#overview

There are 37 types, but without the ext, array and map types, there are less than 32, so 5 bits per column. These bits would be packed at the start of the row. So, for 8 columns there would be 5 bytes. 

But, with MessagePack, there is an overhead of 8 bits per column, so an 8 column row would have 3 more bytes. Message pack probably has a better way of using the minimum size record. 

Row type patterns. Create patterns for each type of row, cache them, and identify them by id number. Then, the ID number goes at the start of each row, 1 byte. With Row patterns, we'd just use the Message Pack values for types. 

For queries, B-Trees would be the usual type of index, but may want to look at: https://sdm.lbl.gov/fastbit/

Optimizations: 

* 5 bit type ids at start of row. Save 3-6 bytes per row
* Remove array, use stream of objects. Save 3 bytes per row.
* Cache strings. Probably dozens to hundreds of bytes per row. 
* Row Patterns. 8-20 bytes per row.  