import 'package:flutter/material.dart';

void main() {
  runApp(const AllInOneEditorApp());
}

class AllInOneEditorApp extends StatelessWidget {
  const AllInOneEditorApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Pro Studio Editor',
      theme: ThemeData.dark().copyWith(
        primaryColor: Colors.deepPurpleAccent,
        scaffoldBackgroundColor: const Color(0xFF121212),
      ),
      home: const HomeScreen(),
    );
  }
}

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  // यह कंट्रोल स्विच बाद में आपके Firebase Admin Panel से जुड़ेगा
  // false = सभी के लिए मुफ़्त (Free)
  // true = पैसे वाला फ़ीचर (Paid / PRO)
  bool isChromaKeyPaid = false; 
  bool isBgRemoverPaid = false;

  void _handleFeatureClick(String featureName, bool isPaid) {
    if (isPaid) {
      // अगर आपने एडमिन पैनल से इसे Paid कर दिया है, तो पेमेंट स्क्रीन खुलेगी
      showDialog(
        context: context,
        builder: (context) => AlertDialog(
          title: const Text('👑 PRO फ़ीचर अनलॉक करें'),
          content: Text(
              '$featureName का इस्तेमाल करने के लिए प्रो प्लान लें (₹99/महीना)।'),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(context),
              child: const Text('रद्द करें'),
            ),
            ElevatedButton(
              onPressed: () {
                Navigator.pop(context);
                // यहाँ Razorpay या Google Play Billing का पेमेंट कोड लगेगा
              },
              child: const Text('अभी खरीदें'),
            ),
          ],
        ),
      );
    } else {
      // अगर Free है, तो सीधे एडिटर खुलेगा
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('$featureName मुफ़्त में खुल रहा है...')),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Canva + KineMaster Studio'),
        actions: [
          // टेस्टिंग के लिए बटन: आप खुद दबाकर देख सकते हैं कि Free से Paid कैसे बदलता है
          IconButton(
            icon: Icon(
              isChromaKeyPaid ? Icons.lock : Icons.lock_open,
              color: isChromaKeyPaid ? Colors.amber : Colors.greenAccent,
            ),
            tooltip: 'Admin Mode: Free/Paid बदलें',
            onPressed: () {
              setState(() {
                isChromaKeyPaid = !isChromaKeyPaid;
                isBgRemoverPaid = !isBgRemoverPaid;
              });
            },
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              'नया प्रोजेक्ट शुरू करें',
              style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 16),
            // मुख्य 2 बटन: वीडियो एडिटर और फोटो डिज़ाइनर
            Row(
              children: [
                Expanded(
                  child: _buildMainCard(
                    title: 'वीडियो एडिटर\n(KineMaster)',
                    icon: Icons.movie_creation_outlined,
                    color: Colors.redAccent,
                    onTap: () => _handleFeatureClick('वीडियो एडिटर', false),
                  ),
                ),
                const SizedBox(width: 12),
                Expanded(
                  child: _buildMainCard(
                    title: 'पोस्टर और डिज़ाइन\n(Canva)',
                    icon: Icons.design_services_outlined,
                    color: Colors.blueAccent,
                    onTap: () => _handleFeatureClick('ग्राफ़िक डिज़ाइनर', false),
                  ),
                ),
              ],
            ),
            const SizedBox(height: 24),
            const Text(
              'स्पेशल टूल्स (ऊपर ताले के बटन से Free/Paid टेस्ट करें)',
              style: TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
            ),
            const SizedBox(height: 12),
            _buildToolTile(
              title: 'Chroma Key (ग्रीन स्क्रीन)',
              subtitle: 'वीडियो का हरा बैकग्राउंड हटाएं',
              isPaid: isChromaKeyPaid,
              onTap: () => _handleFeatureClick('Chroma Key', isChromaKeyPaid),
            ),
            _buildToolTile(
              title: 'AI Background Remover',
              subtitle: 'एक क्लिक में फोटो का बैकग्राउंड हटाएं',
              isPaid: isBgRemoverPaid,
              onTap: () =>
                  _handleFeatureClick('AI Background Remover', isBgRemoverPaid),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildMainCard({
    required String title,
    required IconData icon,
    required Color color,
    required VoidCallback onTap,
  }) {
    return GestureDetector(
      onTap: onTap,
      child: Container(
        height: 140,
        decoration: BoxDecoration(
          color: color.withOpacity(0.15),
          borderRadius: BorderRadius.circular(16),
          border: Border.all(color: color, width: 1.5),
        ),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(icon, size: 40, color: color),
            const SizedBox(height: 10),
            Text(
              title,
              textAlign: TextAlign.center,
              style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 15),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildToolTile({
    required String title,
    required String subtitle,
    required bool isPaid,
    required VoidCallback onTap,
  }) {
    return Card(
      color: const Color(0xFF1E1E1E),
      margin: const EdgeInsets.only(bottom: 10),
      child: ListTile(
        title: Text(title, style: const TextStyle(fontWeight: FontWeight.bold)),
        subtitle: Text(subtitle),
        trailing: Container(
          padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 4),
          decoration: BoxDecoration(
            color: isPaid ? Colors.amber : Colors.green,
            borderRadius: BorderRadius.circular(8),
          ),
          child: Text(
            isPaid ? '👑 PRO' : 'FREE',
            style: const TextStyle(
              color: Colors.black,
              fontWeight: FontWeight.bold,
              fontSize: 12,
            ),
          ),
        ),
        onTap: onTap,
      ),
    );
  }
}
