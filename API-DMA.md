# DMA API Reference

## Contents

**Functions**

`Not a complete list`

* [geneticc_dma_register_transfer](#geneticc_dma_register_transfer)
* [geneticc_dma_create_transfer](#geneticc_dma_create_transfer)
* [geneticc_dma_create_subtransfer](#geneticc_dma_create_subtransfer)

***

## Functions

### geneticc_dma_register_transfer

Marks a transfer ready and sends to the [Transfer System](https://github.com/AddioElectronics/Generic-Array-C-gcc/wiki/DMA#transfer_system).

**Prototype**
bool geneticc_dma_register_transfer(geneticc_dma_transfer_t* transfer)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>transfer</td>
<td>[geneticc_dma_transfer_t*](https://github.com/AddioElectronics/Generic-Array-C-gcc/wiki/DMA#geneticc_dma_transfer_t)</td>
<td>Contains data used to keep track of completed transfers, and a list of sub-transfers which contain data to configure the DMA engine.</td>
</tr>
</table>

**Returns**

`bool`	

True if the transfer was registered, or false if the transfer count has reached the maximum.

**Example**
``` C
int a[100];
int b[100];

//Source and destination used to keep track of what transfers have finished.
geneticc_dma_transfer_t* transfer = geneticc_dma_create_transfer(b, a, 100 * sizeof(int), false);

//Contains configuration data for the DMA engine.
geneticc_dma_subtransfer_t* subtransfer = geneticc_dma_create_subtransfer(b, a, 100 * sizeof(int), transfer, NULL);

//Queue transfer
geneticc_dma_register_transfer(transfer);
```

**Remarks**

It is not recommended to use the Transfer System outside of GeNETiCC's internal functions.

Using your systems native DMA API is faster, as GeNETiCC adds another layer on top of it.

***

### geneticc_dma_create_transfer

[geneticc_dma_transfer_t*](https://github.com/AddioElectronics/Generic-Array-C-gcc/wiki/DMA#geneticc_dma_transfer_t)

Allocates a transfer, and initializes a list used to hold sub-transfers.

**Prototype**
geneticc_dma_transfer_t* geneticc_dma_create_transfer(void* dest, void* src, size_t size, bool free_source)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>dest</td>
<td>void*</td>
<td>Pointer to the destination "object," used to keep track of when a transfer is complete. *Should point to index 0 of the array, or the list.</td>
</tr>
<tr>
<td>src</td>
<td>void*</td>
<td>Pointer to the source "object" for keeping track of when a transfer has completed. *Should point to index 0 of the array.</td>
</tr>
<tr>
<td>size</td>
<td>size_t</td>
<td>Total size of the source array, NOT how many bytes are being transferred</td>
</tr>
<tr>
<td>free_source</td>
<td>bool</td>
<td>Should the "src" be freed upon transfer completion?</td>
</tr>
</table>

**Returns**

`[geneticc_dma_transfer_t*](https://github.com/AddioElectronics/Generic-Array-C-gcc/wiki/DMA#geneticc_dma_transfer_t)`	

Pointer to the transfer.

**Example**
``` C
int a[100];
int b[100];

//Source and destination used to keep track of what transfers have finished.
geneticc_dma_transfer_t* transfer = geneticc_dma_create_transfer(b, a, 100 * sizeof(int), false);

//Contains configuration data for the DMA engine.
geneticc_dma_subtransfer_t* subtransfer = geneticc_dma_create_subtransfer(b, a, 100 * sizeof(int), transfer, NULL);

//Queue transfer
geneticc_dma_register_transfer(transfer);
```

***

### geneticc_dma_create_subtransfer

[geneticc_dma_subtransfer_t*](https://github.com/AddioElectronics/Generic-Array-C-gcc/wiki/DMA#geneticc_dma_subtransfer_t)

Allocates a transfer, and initializes a list used to hold sub-transfers.

**Prototype**
geneticc_dma_subtransfer_t* geneticc_dma_create_subtransfer(ARRAY_PTR dest, ARRAY_PTR src, size_t size, geneticc_dma_transfer_t* transfer, geneticc_dma_subtransfer_flags_t* flags)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>dest</td>
<td>ARRAY_PTR </td>
<td>Pointer to the destination "object," used to keep track of when a transfer is complete. *Should point to index 0 of the array, or the list.</td>
</tr>
<tr>
<td>src</td>
<td>ARRAY_PTR </td>
<td>Pointer to the source "object" for keeping track of when a transfer has completed. *Should point to index 0 of the array.</td>
</tr>
<tr>
<td>size</td>
<td>size_t</td>
<td>The amount of bytes being transferred.</td>
</tr>
<tr>
<td>transfer</td>
<td>geneticc_dma_transfer_t*</td>
<td>The parent transfer. *Can be null for synchronous operations.</td>
</tr>
<tr>
<td>flags</td>
<td>geneticc_dma_subtransfer_flags_t*</td>
<td>Flags used to configure the DMA engine, and hold the status of the transfer.</td>
</tr>
</table>

**Returns**

`[geneticc_dma_subtransfer_t*](https://github.com/AddioElectronics/Generic-Array-C-gcc/wiki/DMA#geneticc_dma_subtransfer_t)`	

Pointer to the sub-transfer.

**Example**
``` C
int a[100];
int b[100];

//Source and destination used to keep track of what transfers have finished.
geneticc_dma_transfer_t* transfer = geneticc_dma_create_transfer(b, a, 100 * sizeof(int), false);

//Contains configuration data for the DMA engine.
geneticc_dma_subtransfer_t* subtransfer = geneticc_dma_create_subtransfer(b, a, 100 * sizeof(int), transfer, NULL);

//Queue transfer
geneticc_dma_register_transfer(transfer);
```

***

