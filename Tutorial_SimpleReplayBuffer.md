> This is the `.md` version of [this Notebook](https://github.com/sankhaMukherjee/RLalgos/blob/master/notebooks/Memory_Buffers.ipynb)

```python
cd ../src
```

    /home/sankha/Documents/programs/ML/RLalgos/src


# SimpleReplayBuffer

This is the simplest type of memory buffer available. It saves all the experiences in the memory, and is able to retrieve them as necessary. Since this relies upon saving the data in memory, there is a specific limit to the amount to memory this buffer will be able to save. You specify _apriori_ how much memory you wish to save. If the cpacity of the new memory becomes too high, this memory buffer will overwrite the old memories. The following sections will show how this memory buffer can be used. 

These are the properties of the `SimpleReplayBuffer` buffer:

1. The simple memory buffer does not care about the type of data that you save within the buffer. The noly thing that it knows is that the data stored is in the form of a tuple.
2. It contains functions that allow you to save the entire buffer on disk, and retrieve it at any point.
3. You can save multiple tuples at the same time
4. You will be able to randomly sample from the memory buffer in a simple manner

Now that we have seen these properties, lst us check them out.


```python
from lib.utils   import ReplayBuffer as RB
```


```python
try:
    del buffer
except:
    pass
buffer = RB.SimpleReplayBuffer(maxDataTuples=5)
```


```python
(buffer.len, buffer.shape)
```




    (0, (0, None))



## 1. Insert Data

Let us now insert some data. Remember that we can insert a maximum of 5 tuples inside it. This is a convinient way of finding out what the current shape and size of the buffer is.


```python
for i in range(7):
    toInsert = (i, i, i)
    buffer.append( toInsert )
    print(f'Length = {buffer.len}, Shape = {buffer.shape}')
```

    Length = 1, Shape = (1, 3)
    Length = 2, Shape = (2, 3)
    Length = 3, Shape = (3, 3)
    Length = 4, Shape = (4, 3)
    Length = 5, Shape = (5, 3)
    Length = 5, Shape = (5, 3)
    Length = 5, Shape = (5, 3)


You can get get the values associated with the buffer directly


```python
f'Data within the memory buffer: {buffer.memory}'
```




    'Data within the memory buffer: deque([(2, 2, 2), (3, 3, 3), (4, 4, 4), (5, 5, 5), (6, 6, 6)], maxlen=5)'



Now let's add one more tuple and see what happens:


```python
buffer.append(('another', 'tuple'))
buffer.memory
```




    deque([(3, 3, 3), (4, 4, 4), (5, 5, 5), (6, 6, 6), ('another', 'tuple')])



As you can see, the buffer pops things at the end. Also it doesn't care what you actually put inside the tuple. It is a simple buffer. You can also insert multiple things within the memory buffer at once. Let's see that in action:


```python
buffer.appendMany([('tuplel', '1'), ('tuplel', '1'), ])
buffer.memory
```




    deque([(5, 5, 5),
           (6, 6, 6),
           ('another', 'tuple'),
           ('tuplel', '1'),
           ('tuplel', '1')])



## 2. Sample Data
Use it to save what you want. Now, remember that you can randomly sample from the buffer. It does nit matter how many you want to sample. This is going to reeturn yoou a sample from its available samples.


```python
buffer.sample(20)
```




    [(5, 5, 5),
     (5, 5, 5),
     ('another', 'tuple'),
     ('another', 'tuple'),
     (5, 5, 5),
     ('another', 'tuple'),
     (6, 6, 6),
     ('another', 'tuple'),
     (6, 6, 6),
     ('another', 'tuple'),
     ('tuplel', '1'),
     ('tuplel', '1'),
     (5, 5, 5),
     (5, 5, 5),
     (5, 5, 5),
     ('tuplel', '1'),
     (6, 6, 6),
     ('another', 'tuple'),
     ('tuplel', '1'),
     ('tuplel', '1')]



## 3. Save and Retrieve Data

Saving and retrieving data is a breeze. This is an important feature. This will allow you to save not only the memory of the curreent game, but also another gane that perhaps yoou yourself played, and saved the state of. More of this when we are describing actors.


```python
folder, name = '../data/memory', 'sample'
buffer.save(folder, name)
```


```python
buffer1 = RB.SimpleReplayBuffer(5)
print(f'Initial memory = {buffer1.memory}')
buffer1.load( folder, name )
print(f'After loading memory = {buffer1.memory}')
```

    Initial memory = deque([], maxlen=5)
    After loading memory = deque([(5, 5, 5), (6, 6, 6), ('another', 'tuple'), ('tuplel', '1'), ('tuplel', '1')], maxlen=5)



```python

```
