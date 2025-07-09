To use Stable in Cabana and plotjuggler, even with public routes, first you need to authenticate:

1. Login to https://stable.konik.ai/ with github.
2. Copy JWT key from browser console cookies (press `F12`):

   <img width="627" alt="image" src="https://github.com/user-attachments/assets/43328dfe-bb39-49c4-9252-7d493573b1bd" />

3. Run following commands followed by JWT eaxxxxxxxx key

   ```
   export API_HOST=https://api.konik.ai/
   ./tools/lib/auth.py jwt 
   ```

4. Get your route under _More info_ and run `op juggle [route]` or `op cabana [route]` as usual.

   <img width="385" alt="image" src="https://github.com/user-attachments/assets/d30f345f-16e8-4e8f-a229-f0906451b9ad" />

5. Optionally recompile Cabana with `scons tools/cabana/` to enable route browsing :

   <img width="329" alt="image" src="https://github.com/user-attachments/assets/c10de4c3-8c08-4dac-8922-617695b4325c" />




