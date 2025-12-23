import React, { useState, useEffect } from "react";

export default function App() {
  const [posts, setPosts] = useState([]);
  const [title, setTitle] = useState("");
  const [author, setAuthor] = useState("");
  const [content, setContent] = useState("");
  const [selectedPost, setSelectedPost] = useState(null);

  // Load posts
  useEffect(() => {
    const saved = JSON.parse(localStorage.getItem("blogPosts"));
    if (saved) setPosts(saved);
  }, []);

  // Save posts
  useEffect(() => {
    localStorage.setItem("blogPosts", JSON.stringify(posts));
  }, [posts]);

  const addPost = (e) => {
    e.preventDefault();
    const newPost = { title, author, content };
    setPosts([...posts, newPost]);
    setTitle("");
    setAuthor("");
    setContent("");
  };

  return (
    <div style={styles.app}>
      <h1 style={styles.heading}>📝 Blog Website</h1>

      {/* CREATE POST */}
      <form onSubmit={addPost} style={styles.form}>
        <input
          placeholder="Blog Title"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          required
        />
        <input
          placeholder="Author Name"
          value={author}
          onChange={(e) => setAuthor(e.target.value)}
          required
        />
        <textarea
          placeholder="Write your blog content..."
          value={content}
          onChange={(e) => setContent(e.target.value)}
          required
        />
        <button>Add Blog</button>
      </form>

      {/* BLOG LIST */}
      <h2>All Blogs</h2>
      {posts.length === 0 && <p>No blogs yet</p>}

      {posts.map((post, index) => (
        <div key={index} style={styles.card}>
          <h3>{post.title}</h3>
          <p><b>Author:</b> {post.author}</p>
          <p>{post.content.slice(0, 100)}...</p>
          <button onClick={() => setSelectedPost(post)}>Read More</button>
        </div>
      ))}

      {/* MODAL */}
      {selectedPost && (
        <div style={styles.modalOverlay}>
          <div style={styles.modal}>
            <h2>{selectedPost.title}</h2>
            <p><b>Author:</b> {selectedPost.author}</p>
            <p>{selectedPost.content}</p>
            <button onClick={() => setSelectedPost(null)}>Close</button>
          </div>
        </div>
      )}
    </div>
  );
}

/* ---------------- STYLES ---------------- */
const styles = {
  app: {
    maxWidth: "800px",
    margin: "auto",
    padding: "20px",
    fontFamily: "Arial",
    background: "#f4f6f8",
  },
  heading: {
    textAlign: "center",
    color: "#4f46e5",
  },
  form: {
    display: "flex",
    flexDirection: "column",
    gap: "10px",
    background: "#fff",
    padding: "15px",
    borderRadius: "8px",
    marginBottom: "20px",
  },
  card: {
    background: "#fff",
    padding: "15px",
    marginBottom: "15px",
    borderRadius: "8px",
  },
  modalOverlay: {
    position: "fixed",
    top: 0,
    left: 0,
    right: 0,
    bottom: 0,
    background: "rgba(0,0,0,0.5)",
    display: "flex",
    alignItems: "center",
    justifyContent: "center",
  },
  modal: {
    background: "#fff",
    padding: "20px",
    borderRadius: "8px",
    width: "90%",
    maxWidth: "500px",
  },
};

