* The Vocab class represents the mappings from strings to string indices and back.
* Main methods/attributes:
  * constructor: construct from a counter object or any map that maps each string to an integer (the count). 
  * `stoi`: map from string to index
  * `itos`: array returning the string for some index
  * `string2onehot(string)`: create a dense one-hot vector for the string
  * `onehot2string(vector)`: convert a dense one-hot vector to the corresponding string
* Can add additional symbols (e.g. padding). 
