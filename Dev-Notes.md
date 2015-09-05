# Test different primitive types

First force a QUAD_STRIP in the beginning of BEGIN_END:
```
if (parameter == NV097_SET_BEGIN_END_OP_TRIANGLE_STRIP) {
    parameter = NV097_SET_BEGIN_END_OP_QUAD_STRIP;
}
```

Then on finishing the draw call, force our hack which replaces TRISTRIPS with 100 vertices with our new mesh

```
/* Unit test for drawing ops */
#if 1
if (pg->primitive_mode == NV097_SET_BEGIN_END_OP_QUAD_STRIP) {
  if (pg->gl_draw_arrays_count[0] == 100) {
    pg->draw_arrays_length = 1;
    pg->gl_draw_arrays_count[0] = 8;
    pg->gl_draw_arrays_start[0] = 0;
    GLfloat xyz[] = {
         -1.5f, -0.5f, 0.0f, // A
         -1.5f, 0.5f, 0.0f, // B

         -1.0f, -0.5f, 0.0f, // D
         -1.0f, 0.5f, 0.0f, // C

          1.0f, -0.5f, 0.0f, // A
          1.0f, 0.5f, 0.0f, // B

          1.5f, -0.5f, 0.0f, // D
          1.5f, 0.5f, 0.0f, // C
    };
    static GLuint b = -1;
    if (b == -1) { glGenBuffers(1, &b); }
    glBindBuffer(GL_ARRAY_BUFFER, b);
    glBufferData(GL_ARRAY_BUFFER, sizeof(xyz), xyz, GL_STREAM_DRAW);
    glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, NULL);
  } else {
//    pg->shader_binding->gl_primitive_mode = GL_TRIANGLE_STRIP;
    printf("\n\n\n\n%d\n\n\n\n", pg->gl_draw_arrays_count[0]);
  }
}
#endif
```