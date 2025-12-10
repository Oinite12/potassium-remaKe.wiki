The following custom contexts are added by RE:Potassium:

<table>

<tr>
<th>Primary key</th>
<th>Context table</th>
<th>Description</th>
</tr>

<!-------------------->
<tr>
<td><code>kali_extinct</code></td>
<td>

```lua
{
  kali_extinct = true,
  other_card = card_key, --[[STRING]]
}
```

</td>
<td>Occurs when a card goes "extinct". Sent by Gros Michel, Cavendish, Blue Java, Potassium in a Bottle, Banana Bean, Glopendish, anything with the Banana sticker, and any card during "The Peel" banana blind.<br>More specifically, it is sent by <code>Glop_f.evaluate_extinction()</code> if <code>is_banana</code> is true.</td>
</tr>
<!-------------------->

</table>