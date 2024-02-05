```javascript
import React, { useState, useEffect } from 'react';
import styled from 'styled-components';

const Wrapper = styled.div`
  display: flex;
  width: 100%;
`;

function App() {
   return (
     <Wrapper>
       <p>Hello World!</p>
     </Wrapper>
   )
}

export default App;
```