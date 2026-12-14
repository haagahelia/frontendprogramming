---
title: 'Networking Example'
sidebar_label: 'Nasa example'
sidebar_position: 4
---
Before using a REST API, it's essential to read its documentation. This will help you understand how to make API calls and how the response payload looks like.

### NASA APOD API
The following example uses the **NASA APOD** API, that displays daily astronomy picture or video (https://api.nasa.gov/). The v2 endpoint returns an array of APOD records. The example uses its first (latest) record to display the daily image and title.

Rest API can be called by using the following URL using the `GET` method:
https://science.nasa.gov/wp-json/wp/v2/apod-basic

The response payload is an array of APOD objects, one for each returned day. Each object contains `title`, `url`, and `hdurl` properties. The `url` links to the APOD article; `hdurl` is the full-size image URL when available. The `media_type` property indicates whether the daily media is an image, video, or another type.

#### State for response data
We will create a React app that calls the NASA APOD API and displays the daily image and title. We need a state to store data from the response (image URL, APOD article URL, title, and media type). Let's first define a type for our state:
```ts
type ApodData = {
  date: string;
  explanation: string;
  media_type: string;
  title: string;
  url: string;
  hdurl?: string;
}
```
The, we define a state where payload is stored:
```ts
// State to store payload
const [data, setData] = useState<ApodData | null>(null);
```
:::info
Defining types is not strictly required in this case. However, using explicit types improves code readability for other developers (or even for your in the future). For instance, `useState<ApodData>` clearly indicates the expected structure of the state. TypeScript will also alert you if you try to access a property that doesn't exist.
:::

#### Fetch
The fetch API call is made inside the `useEffect` hook, and the second argument is an empty array because we want to send requests only once after the first render.

When the response arrives, the response data is saved to the `data` state, and UI is re-rendered automatically by React.
```js
useEffect(() => {
  fetch('https://science.nasa.gov/wp-json/wp/v2/apod-basic')
  .then(response =>  { 
    if (!response.ok)
      throw new Error("Error in fetch: " + response.statusText);  
    
    return response.json();
  })
  .then(responseData => setData(responseData[0]))
  .catch(err => console.error(err))
}, []);
```
#### Display data
Then, we will use conditional rendering. We will check the `media_type` and render an image when available, or link to the APOD article for other media. We use optional chaining (`?`) to safely access the `data` object that might be `null` or `undefined`.
```tsx
if (data?.media_type === "image" && data.hdurl) {
  return (
    <>
      <h1>Explanation: {data?.title}</h1>
      <img alt="APOD image" src={data.hdurl} />
    </>
  );
}
else {
  return (
    <>
      <h1>{data?.title}</h1>
      <a href={data?.url}>View the APOD article</a>
    </>
  );
}
```
Or using inline conditional rendering
```jsx
return (
  <>
    <h1>{data?.title}</h1>
    {data?.media_type === 'image' && data.hdurl
      ? <img alt="APOD image" src={data.hdurl} />
      : data?.url && <a href={data.url}>View the APOD article</a>}
  </>
);
```
The component looks now the following:

![Nasa API example](./img/nasa2.png)

To show loading indicator, we can create a state to track the loading status. The intial value of the state is `false`
```tsx
const [loading, setLoading] = React.useState(false);
```
We update it's value to `true` when the fetch starts. We then set it back to `false` using the `finally` statement, which executes whether the fetch succeeds or fails.
```tsx
React.useEffect(() => {
  //highlight-next-line
  setLoading(true);
  fetch('https://science.nasa.gov/wp-json/wp/v2/apod-basic')
    .then(response => { 
      if (!response.ok) throw new Error("Error in fetch: " + response.statusText);  
      return response.json();
    })
    .then(responseData => setData(responseData[0]))
    .catch(err => console.error(err))
    //highlight-next-line
    .finally(() => setLoading(false));
}, []);
```
And we display text "Loading..." if the `loading` state is `true`.
```tsx
if  (loading) {
  return <p>loading...</p>
}
else {
  return (
    <>
      <h1>{data?.title}</h1>
      {data?.media_type === 'image' && data.hdurl
        ? <img alt="APOD image" src={data.hdurl} />
        : data?.url && <a href={data.url}>View the APOD article</a>}
    </>
  );    
}
```
:::note
In the NASA APOD example, we made a network request using the `useEffect` hook because we wanted to display the APOD image once after the component is rendered the first time. When a request requires some user input, such as pressing a button, you can trigger the request within the button's `onClick` event handler, and the `useEffect` hook is not needed. You should avoid using unnecessary `useEffect`s as it increases the complexity of the component.
:::

In proper React applications, you might use some data fetching library such as Tanstack Query or SWR. By using these, you can significantly enhance the performance, reliability, and maintainability of your React applications. They provide a lot of nice features such as data caching, automatic refetching, error handling etc. Read more about `useEffect` alternatives in https://react.dev/reference/react/useEffect#what-are-good-alternatives-to-data-fetching-in-effects. 

---
### Further reading
- **Tanstack Query**: *"Tanstack Query (formerly React Query) is often described as the missing data-fetching library for React, but in more technical terms, it makes fetching, caching, synchronizing and updating server state in your React applications a breeze."* 
https://tanstack.com/query
- ***SWR*** SWR (https://swr.vercel.app/) is similar to Tanstack Query.