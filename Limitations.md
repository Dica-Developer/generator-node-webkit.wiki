## on dist creation
<table>
  <th>current platform</th>
  <th>target platform</th>
  <th>possible</th>
  <tr>
    <td>win</td>
    <td>mac</td>
    <td>:heavy_minus_sign:</td>
  </tr>
  <tr>  
    <td>win</td>
    <td>linux</td>
    <td>:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td>win</td>
    <td>win</td>
    <td>:heavy_check_mark:</td>
  </tr>
  <tr>
    <td>linux</td>
    <td>mac</td>
    <td>:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td>linux</td>
    <td>linux</td>
    <td>:heavy_check_mark:</td>
  </tr>
  <tr>
    <td>linux</td>
    <td>win</td>
    <td>:heavy_check_mark:</td>
  </tr>
  <tr>
    <td>mac</td>
    <td>mac</td>
    <td>:heavy_check_mark:</td>
  </tr>
  <tr>
    <td>mac</td>
    <td>linux</td>
    <td>:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td>mac</td>
    <td>win</td>
    <td>:heavy_check_mark:</td>
  </tr>
</table>

## on tools on dist creation
A windows distribution is only a exe file that is copied together from the sources. This is implemented in a platform independent way.

The mac dist is dmg file. For creation the tools hdiutil and osascript are necessary. This works only on a mac.

The linux dist can be a deb or a rpm package. For creation we use the tool checkinstall.