# `nigeLab` _Shortcuts_ #
> _Easier indexing to prevent cumbersome array references and iterations._

## Initial Updates ##
_**FB:** (Part 1)_
> 2020-01-29  
### Summary ###
> I've re-written the `subsref` methods of `Tank` and `Animal` to take care of some unexpected behavior. 
> A [`Block`](nigeLab_Concepts_Parsing#Block) revision will follow soon (tomorrow).
> To summarize:
> * The `{}` operator can be used to access the Children objects of the layer below or two layers below. 
>   + That means that you can access `Block` and `Animal` objects directly from the `Tank` level.

---

## Details ##
> Use `{}` brackets to access hierarchical elements more easily.

### Standard Use ###
* `A = tankObj{aa};` is equivalent to `A = tankObj.Children(aa);`
* `B = tankObj{aa,bb};` is equivalent to `B = tankObj.Children(aa).Children(bb);`  

> _**Note: `nigeLab.Animal` changes its behavior** (depending on if it is a scalar or vector object)_

### Scalar case ###
> Use of single-index with `{}` is allowed for scalar objects.  
* If `nigeLab.Animal` or `nigeLab.Tank` is scalar, then using a single index returns the corresponding element of the `.Children` (array) property of "_Child_" `nigelObj` objects.  

#### Example 1 ####
> Return first `Block` directly from `Animal` using _numeric_ indexing.
```Matlab
bb = 1;
B1 = animalObj{bb};
B2 = animalObj.Children(bb);
```  
* `B1` and `B2` are equivalent.

#### Example 2 ####
> Don't do this, please.  
```Matlab
bb = 1;
cc = 1:64; % Channels? Who knows
B = animalObj{bb,cc}; % This will throw a warning
```  
* Issues a warning and ignores all index arguments except `bb` (the first)
  + This effectively makes the previous statement equivalent to:  
```Matlab
bb = 1;
B = animalObj.Children(bb);
```  

---

### Vector Case ###
> Use of `{}` with vector `nigelObj` objects requires two indexing subscripts. 
* If `nigeLab.Animal` or `nigeLab.Tank` is a vector, then two indexing subscript arguments are required. 
  + The first subscript argument addresses the `Animal` object(s) to be accessed.
  + The second subscript argument references the `.Block` object(s) from the `.Children` (array) property of the `Animal` objects returned by the first argument. 
* Since that is slightly confusing, see the **[examples](#example-3)** below.  

#### Example 3 ####
> Return the first three `Block` objects from the second and fourth `Animal` in the array.  
```Matlab
aa = [2,4]; % Animal indices from array
bb = 1:3;   % Block indices (must have at least 3 in .Children)
% Standard "old-fashioned" way:
blockArray1 = animalObj(aa).Children(bb);
% Nigel syntax:
blockArray2 = animalObj{aa,bb};
% Alternatively: 
blockArray3 = tankObj{aa,bb};
```  
* The objects returned by `blockArray1`, `blockArray2`, and `blockArray3` are equivalent.

> ** NOTE: **  
> `B = animalObj{bb};` is unsupported for nigeLab.Animal arrays.
> * To access `nigeLab.Animal` indexed by `bb` from an array:
> ```Matlab
> A = animalObj(2); % Second animal in animalObj array
> ```

---

## Advanced Scalar Indexing ##
### Multi-Object Indexing ###
> Access indexed elements from **multiple objects** at the same time using `{}`-indexing.  
   
#### Example 4 ####
> Return the first `Block` from `.Children` property of `tankObj.Children([1,2])`
> * _(Note: tankObj should always be scalar)_  

```Matlab
aa = [1,2]; 
bb = 1; 
B = tankObj{aa,bb}; % Is valid
```

#### Example 5 ####
> Return the first and third `Block` objects from `.Children` property of `tankObj.Children([1,2])`  
```Matlab
aa = [1,2];
bb = [1,3];
B = tankObj{aa,bb}; % Is also valid
```
* _**Note:** for this to work, the corresponding `.Children` arrays must be **large** enough_  

### Key-based Indexing ###
> Use `'Key'` in place of numeric indexing subscript arguments.  
* Indices (`aa` and `bb` in examples) do not need to be _numeric_.
* `'Public'` field of `'Key'` property `struct` can be used equivalently.
  + `'Key'`: Random "unique" alphanumeric char array (starts with alphabetical element always)
  + For example, you could use a numeric vector for the first index and a `'Key'` as the second index. 
  + **To address multiple objects at once using `'Key'`-indexing, assign each `'Key'` as a cell array element.**
* _**Note:** Unlike *numeric*-indexing, `'Key'`-indexing will not throw an error if an "out-of-range" key is requested._  
  + For example, if a `Block` `'Key'` has no valid matches, the `Block` corresponding to it is returned as an `empty` `Block` object.

#### Example 6 ####
> Return **(scalar)** `Block` that matches `key1`, searching all elements of `.Children` of `tankObj.Children([1,2])`.  
```Matlab
aa=[1,2];
bb=key1; % e.g. key1 = getKey(blockObj1,'Public');
B = tankObj{aa,bb};
```

#### Example 7 ####  
> Return the `Block` object or array for elements matching `key1` or `key2` in the `.Children` property of `tankObj.Children([1,2])`  
```Matlab
...
% Processing returns key1, key2
% Keys to two blocks of interest
...
aa = [1,2];
bb={key1,key2};
B = tankObj{aa,bb};
```

### Asymmetric indexing ###
> `{}` allows **asymmetric indexing**, which applies different index subscripts to each element in an array. 
* Works with _numeric_ or _`'Key'`_-based indexing subscripts.
* Each returned element is contained in a cell array.
* The second argument must be a cell of cells, with the same number of cells as indices in the first subscript argument.

#### Example 8 ####
> Return the first `Block` in the `.Children` property of `tankobj.Children(1)`
> * Simultaneously, return the first two `Block` objects in the `.Children` property of `tankObj.Children(2)`  
>   + _**Note:** Returned array `B` could be: `empty`, `scalar`, or `[1 x 2] nigeLab.Block` array._  
```Matlab
B = tankObj{[1,2],{1,[1,2]}}; 
``` 

#### Example 9 ####
> Use `'Key'`-indexing instead of _numeric_ indexing for **asymmetric** access.  
```Matlab
B = tankObj{[1,2], {key1, {key2 key3} } };
```  
* This looks for a match to `key1` among the `Block` objects in the `.Children` property of `tankObj.Children(1)`
* Simultaneously, this looks for `Block` objects with matches for `key2` and `key3` in the `Block` objects in the array `.Children` of `tankObj.Children(2)`  

#### Example 10 ####
> You can go crazy with this apparently. _(FB had too much fun it looks like)_  
```Matlab
B = tankObj{ {keya1, keya2} , {keyb1, {keyb2 keyb3} } };
``` 
* _Technically_, this is supported, but it probably needs more testing and may lead to unexpected results.  

#### Example 11 ####
> Don't do this, please.  
```Matlab
B = tankObj{ [1,2], {1, {key1 key2} } };
``` 
Mixing _numeric_ and `'Key'`-based indexing for a **single** index argument is **not** supported.  

---

## Initial Updates ##
_**FB:** (Part 2)_
> 2020-01-30  
  
### Summary ###
> [Block](nigeLab_Parsing_Block) `subsref` method is now working as **Nigel** intended _(although who knows what goes on in his head)_
> 
> * By using `{}` in conjunction with [`nigeLab.defaults.Shortcuts`](#Configuring-Shortcuts), it is possible to directly reference `Block` elements two levels below the `Block` hierarchical level.
>   + This makes it convenient to work with various fields such as [`nigeLab.Block.Channels.Spikes`](nigeLab_Concepts_FieldType#Channels), which have extra '.' elements and long, cumbersome names for weary fingers to type.   

---

## Configuring Shortcuts ##
> **[`default.Shortcuts`](nigeLab_defaults#Shortcutsm)** now has a new format.
* `default.Shortcuts` now returns a `struct`. Each field of the returned `struct` is a shortcut _keyword_.
  + Each _keyword_ `struct` field contains a secondary `struct` with two fields:
    - **`subfields`**: A cell array of char arrays, each starting with a **[`FieldType`](nigeLab_Concepts_FieldType)** (e.g. `'Channels'`) and listing in order the `'.'`-indexed fields to get to the _Shortcut_.
    - **`indexable`**: A logical array that must have the same number of elements as its corresponding `subfields` entry. Each logical element indicates that its corresponding `subfields` entry requires `()`-based numeric indexing (if `true`) or not. 

### Example 12 ###
> Access the first 100 samples in the `'Raw'` data of the channel `iCh`  
```Matlab
% Typical, boring "hooman" way:
snippet = blockObj.Channels(iCh).Raw(1:100);
```  
By configuring [`~/+nigeLab/+defaults/Shortcuts.m`](#Configuring-Shortcuts), we can make the same reference shorter.  
* In the `+defaults` file, add:  
```Matlab
pars.x.subfields = {'Channels', 'Raw'};
pars.x.indexable = [true      , true];
```

* Next, run:  
```Matlab
% Load new Shortcuts parameters directly from +defaults file
updateParams(blockObj,'Shortcuts','Direct');
```  

* Now, the _Shortcut_ should work:  
```Matlab
% Typical, boring "hooman" way:
snippet1 = blockObj.Channels(iCh).Raw(1:100);
% Exciting, superior "Nigel" way:
snippet2 = blockObj{'x',iCh,1:100};
```
* In this example, `snippet1` and `snippet2` are equivalent.  
  + Notice that the _Shortcut_ keyword is the **same** as the corresponding `field` in the _Shortcuts_ `struct`, but does not need to correspond to any existing field in the `Block` object or relate in any way to its **[`Fields`](nigeLab_Concepts_Field)**.  

### Example 13 ###
> Use [_Shortcuts_](#Configuring-Shortcuts) to access samples of a digital stream.  
```Matlab
% Inferior "hooman" method:
snippet = blockObj.Streams.DigIO(iCh).data(1:100);
```  
  
* First, add the following to the [config file](#Configuring-Shortcuts):  
```Matlab
  pars.io.subsfield = {'Streams', 'DigIO', 'data'};
  pars.io.indexable = [false    , true   , true];
```  
* Notice that **[`'Streams'`](nigeLab_Concepts_FieldType#Streams)** is not `()`-indexed. In any reference to **`'Streams'`**, it is strictly `.`-indexed. 
  + e.g. `value = blockObj.Streams.(streamsField).(substreamsField);`  

After updating _Shortcuts_ parameters (see [above](#Example-12)) **`'Streams.DigIO'`** can be referenced more easily:  
```Matlab
k = getStreamIndex(blockObj,'trial-running');
% Carpal-tunnel-inducing "hooman" method:
snippet1 = blockObj.Streams.DigIO(k).data(1:100);
% Undeniably optimal Nigel way:
snippet2 = blockObj{'io',k,1:100};
```
* The returned values of `snippet1` and `snippet2` are equivalent.  

### **Direct** indexing ###
> Use even more compact indexing syntax  
* Fields in `Channels` **[`FieldType`](nigeLab_Concepts_FieldType)** defined in **[`Fields`](nigeLab_Concepts_Field)** of the `Block.m` [default file](nigeLab_defaults#Blockm) may be indexed **directly** from `Block`.  

#### Example 14 ####
> Use two `()`-based indices instead of three:  
```Matlab
% For Nigel, when he is feeling sensible:
snippet1 = blockObj.Channels(iCh).Raw(1:100);
% For Nigel, when he is feeling fancy:
snippet2 = blockObj.raw(iCh,1:100);
```  
* The returned values of `snippet1` and `snippet2` are equivalent.  
  + _(See example _re: `'x'`_ [above](#Example-12) for explanation of setting up this style of shortcut for `'raw'`)_

## Advanced Array Indexing ##
> _**Warning:** _Advanced_ indexing is only available in {}, not using **[direct](#Direct-Indexing)** indexing!_ 

### Symmetric Array Indexing ###
> Return identically indexed elements using a single array. 
* This may be convenient when you are accessing something like `Raw` data, which should have an identical number of samples for each amplifier channel of a given recording (`Block`).

#### Example 15 ####
> Return the first ten samples from the first two channels. 
```Matlab
% Infuriatingly verbose "hooman" method:
snippet1 = nan(2,10);
for iCh = 1:2
   snippet1(iCh,:) = blockObj.Channels(iCh).Raw.data(1:10);
end

% Refined, elegant Nigel way:
snippet2 = blockObj{'raw',[1,2], 1:10};
``` 
* The values returned in `snippet1` and `snippet2` are identical.  

### Asymmetric Array Indexing ###
> Access different indices in different channels using curly brackets.
  * This makes it possible to return different numbers of elements from an array.
    + This is particularly useful, for example, if you think different [`Channels`](#nigeLab_Concepts_FieldType#Channels) sub-fields should return different numbers of elements based on indexing derived elsewhere.

#### Example 16 ####
> Return the first sample from channel 1, and the first two samples from channel 2.  
```Matlab
% Nigel would be unlikely to use it this way:
C = blockObj{'raw',[1,2],{1,[1,2]}};
``` 
* This returns a `cell array` in `C`, which the first sample from channel 1 in its first `cell` and the first two samples from channel 2 in its second `cell`.

#### Example 17 ####
```Matlab
% Nigel would do this though:
C = blockObj{'spikes',[1,2],{1,[1,2]}}; % Spikes likely to have different # per channel
``` 
* This returns a `cell array` in `C`, which contains the first spike of channel 1 in its first `cell` and the first two spikes of channel 2 its second `cell`.

### Warning 
> _**Note:** The operator **end** is not available in shortcuts!_